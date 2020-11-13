# Part 2: Fold

Before we go on, let's work in some type theory. C/C++ makes it kinda hard to talk about function types, because it writes the return type on the left-hand side, and the arguments (inputs) on the right. This makes little logical sense, when you think about functions in general: something that, given an input, produces a value. That's why we're inclined to use the `A => B` notation for functions in type theory. `A => B` would be a function that takes some `A` type and, somehow, produces a value of type `B`. For multiple parameters, we can write `(A, B) => C`, which means: taking `A` and `B`, we return `C`, but we can also use the fact that tuples are always fully evaluated (eg. you can't really get to `B` without specifying `A`) to write this as `A => B => C`, or `A => (B => C)`. This might look weird, but you can read it as: "given an `A`, I get a function that now needs a `B` to produce `C`". This way, we don't have to use special notation for multiple arguments and can actually use the `(A, B)` for tuple types instead!

To say that a function is of type `T`, we write `func : T`. Let's look at some function types now, just to make sure this sinks in:

```haskell
printf : const char* => void
+      : int => int => int
map    : (T => U) => Sequence<T> => Sequence<U>
```

To read `map`, start from the left: it takes a sequence of some type `T`, a function from `T => U` and returns a sequence of `U`s. When you remember that we want _pure_ functions, that is, functions that can only operate on inputs, the only way to get a sequence of `U`s is to use the two inputs: a transformer from `T` to `U` and a sequence of `T`s!

Compare the official C++ reference type for `std::transform` and the type-theoretic definition of `map`. Remember that they're representing the same function, the main difference being that `map` is actually kinda telling you what it's doing, while `transform` is quite vague:

```cpp
template <class InputIterator, class OutputIterator, class UnaryOperation>
  OutputIterator transform (InputIterator first1, InputIterator last1,
                            OutputIterator result, UnaryOperation op);
```

Same stuff, less baggage. For one, like many of the `std::` functions, it isn't transparent and requires us to _know_ that the first and second argument (even though they're of the same type) are the `first` and `last` member of the sequence and not... something else. This is just bad practice, imho.

## Anyway... Fold!

We have seen that many functions can be written using the `map` construct above! Could we do this for all functions? Well, no. In short, the first problem appears when we realize that the map function always returns a sequence, and that sequence is always of the same length as the input. This tells us that something like filtering would be impossible (eg. give me only the even numbers from this array). To bridge that gap, we need to figure out what other function families there are, that aren't map! Let's turn our head to the extreme: what if we want to make a single value out of a sequence of values (something like a sequenced sum, product, etc).

Let's look at some examples:

```cpp
int sum(Sequence<int> in_)
{
  int result;
  for(auto i : in_) result += in_;

  return result;
}

String concat(Sequence<String> in_)
{
  String result;
  for(auto i : in_) result = fmt::format("{}{}", result, in_);
 
  return result;
}

int totalLength(Sequence<String> in_)
{
  int result;
  for(auto i : in_) result += i.length();
 
  return result;
}
```

As we can see, these functions have the shape:

```haskell
sum         : Sequence<int> => int
concat      : Sequence<String> => String
totalLength : Sequence<String> => int
```

In short, we can abstract away everything and leave:

```haskell
fn : Sequence<T> => U
```

If we look back, using the knowledge we now have about type theory, we'll see that all the `map`-derived functions were of the shape `fn : Sequence<T> => Sequence<U>`, such that you feed them a sequence of one type and they return a sequence of another. What we have here is similar, but with one more ingredient: it _reduces_ the sequence to a single value! That's why this family of functions is usually simply called "reduce" or "fold".

> As always, C++ has an annoying `std::` version called `std::accumulate`. Why choose longer versions of names established 60 years ago... I just don't know.

So... how does this work? Well, let's take a look at an example in some pseudocode:

```cpp
template<typename T, typename U>
U fold(std::function<U(T, U)> fn_, Sequence<T> in_, U start_)
{
  U result = start_;
  for(T i : in_) result = fn_(i, result);
  return result;
}
```

Let's look at the type signature for `fold`:

```haskell
fold : (T => U => U) => Sequence<T> => U
```

What's happening there? Try and figure it out! Read from left to right: 
- given a way to transform `T` and one `U` into a new `U` 
- and a sequence of `T`s, 
- a starting value into which to... eh... _accumulate_ values, of type `U`,
- returning a value of type `U`!

> Try to look at both of these things. See how they're the same.

Let's rewrite the three examples above with the `fold` function here:

```cpp
// sum : Sequence<int> => int
fold([](int n_, int result_){ return n_ + result_; }, { 1, 2, 3 }, 0);

// concat : Sequence<String> => String
fold([](String s_, String result_){ return fmt::format("{}, {}", result_, s_); }, 
    { "work", "eat", "sleep" }, "It would be nice to wake up"); 

// totalLength : Sequence<String> => int
fold([](String s_, int result_){ return result_ + s_.length(); }, { "eat", "work", "sleep" }, 0);
```

We can implement these functions to hide the internals, by just passing the sequence in as an argument, like so:

```cpp
int sum(Sequence<int> in_)
{
    return fold([](int n_, int result_){ return n_ + result_; }, in_, 0);
}
```

## Breakdown

The reason for us learning about `folds` isn't so that we could implement a sum, however. It's that we can see how many of the functions we know and love are actually the same function. Instead of having to rewrite the whole loop, we can just supply a different smaller function and starting value to get a result. Let's just break an example down a bit, to see what's really happening. We'll focus on the line `result = fn_(i, result)`:

```cpp
fold([](String s_, int result_){ return result_ + s_.length(); }, { "eat", "work", "sleep" }, 0);
```

When we start applying the fold, the `result` is set to the starting value (0). Then we enter the first `fn_` call with the first value of the sequence (`"eat"`) and the result value (0). The `fn_` is actually the lambda we supplied, so it adds the result to the length of the string, getting `0 + "eat".length() = 0 + 3 = 3`.

The result that comes back now is `3`, which goes into the next lambda, getting `3 + "work".length() = 3 + 4 = 7`. 

Next, we go from `7` to `7 + "sleep".length() = 7 + 5 = 12`. 

This is the last member of the sequence, so we just return this from the function: our final return is 12, which is exactly the sum of the lengths of the three words.

> Why not just write a loop? For loops, as we've seen, are used to implement both `map` and `reduce`. It means that the for loop doesn't give us any semantical information: we can't guess what it does and what it will return by just having it there. Quite differently, having a `map` means: given one array, I apply this function to all elements and get another array back. If we have a `fold`, it says: given an array and a starting value, we transform that array into a single value. This _means_ something and is clearer to everyone who wants to read it.

## Filtering via fold

If we look at the general type of a fold, we can see that it always returns a function of type `Sequence<T> => U`. `T` and `U` are generic and can be substituted with any type. What this means is that we can, for example, substitute `T` with `int`, and `U` with `Sequence<int>`. This way, all of a sudden, we get: `Sequence<int> => Sequence<int>`! You might be thinking: wow, but that wasn't what folding did! The complete picture is a bit more complicated, and for that, we have to look at the full type:

```haskell
fold : (T => U => U) => Sequence<T> => U
```

or in our case:

```haskell
weirdFold : (int => Sequence<int> => Sequence<int>) => Sequence<int> => Sequence<int>
```
What does this mean? How do we use it?! Well, we what this is saying is (same as before, left to right):
- given a way to transform `ints` and one `Sequence<int>` into a new `Sequence<int>`, 
- and a sequence of `ints`, 
- and a starting `Sequence<int>`,
- we get back a `Sequence<int>`!

Example time? Let's start small and filter all even numbers from an array:

```cpp
fold([](int n_, Sequence<int> result_)
    { 
        if(n_ % 2 == 0) result_.push_back(n_); return result_; 
    },
    { 1, 2, 3, 4, 5, 6 }, {});

// - starts with the empty array {}
// - passes (1, {}) as input, returns {}
// - passes (2, {}) as input, returns {2}
// - passes (3, {2}) as input, returns {2}
// - passes (4, {2}) as input, returns {2, 4}
// - passes (5, {2,4}) as input, returns {2, 4}
// - passes (6, {2,4}) as input, returns {2, 4, 6}
// done! we return {2, 4, 6}!
```

Now let's make it work with ANY boolean function that we can think of:

```cpp
Sequence<int> filter(std::function<bool(int)> predicate_, Sequence<int> in_)
{
    Sequence<int> empty{};
    return fold([](int n_, Sequence<int> result_)
    {
        if(predicate_(n_))
            result.push_back(n_); 
        return result_;
    }, in_, empty);
```

Okay, that was a lot! So, what does this have to do with game development? Well, for one, game development is one of the most semantically complex things out there, and it uses a lot of implicit recursion (for example, if you think about it, the main loop is a semi-infinite loop recursing on the previous step's inputs). As we've seen before, we have a sequence of systems that we basically `map` over to get them to do anything, so figuring this stuff out is like taking round-about ways to get to the bottom of all of these things, focusing on how to be more explicit, and have a better idea of where we can save time by not repeating ourselves.

> You can actually fold different things, and not just sequences. You can actually fold any data structure that you know of, for different reasons. _Actually_, whenever you have an algorithm on a data structure, it's pretty much always a fold! Isn't that funny? They teach you all of these things, and then I come here and tell you they're all the same...

> As an exercise to the reader, do you think we can implement `map` using `fold`?! Can we do the opposite? Write to me about it!

## MapReduce

As a gigantic point at the end, let's remember that we didn't just start talking about functional programming because it's cool, or because we need it. We started because of ECS. ECS is, by design, a functional framework. Our systems are functions, components are data, and the whole game is a map of those systems over that data! This is good for more than one reason, but one of them is the boon of having multiple vectors of parallelization open to us. One of those is similar to what you might find in big data research with (the aptly named) MapReduce. Here's a hello-world image of how to count the number of words found in a file using Hadoop, Apache's implementation of MapReduce:

![](https://bigdatapath.files.wordpress.com/2018/04/12.png)

By using an approach like this, something like counting the number of times a word appears in the file, which would usually look like a task that requires us to be aware of the **whole file** all the time, can be split into separate chunks. The question then becomes: can we do the same to our game? Can we dissolve it into parts and send it to different GPUs to render faster? Can we use this for cloud computing?

> Send me your thoughts!