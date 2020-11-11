# Functional Detour -- Map & Reduce

With the advent of lambda (nameless) functions in many mainstream languages, a lot of functional programming paradigms come to the foreground as well. While many of these are useful by themselves, there's still some terminology that's useful in the FP community that might be of use to us too, especially given how ECS is a very pure functional system.

The basis of FP is that functions are first-order members of the language, meaning that they can be _values_. This is, for example, made somewhat true in C++, where you can pass a function pointer, `std::function<F>`, or other function-like object, around. This enables us to raise the abstraction level of our code a bit. For example, we can build interfaces that do not depend on algorithm implementations by extracting them as arguments. As an example, imagine this code that takes an array, sorts it, and then draws a bar graph of it to the screen:

```cpp
void sortRender(Sequence<int> arr_)
{
  drawArray(arr_);
  auto& sorted = fixedSortAlgorithm(arr_); // type: Sequence<int> sortAlgorithm(Sequence<int>);
  drawArray(sorted);
}
```

If we now want to try this function with another sort function, we would have to copy/paste it and make another version, use template metaprogramming or pass an `enum` that would `switch` through the options within it. A much cleaner option would be to do the following:

```cpp

void sortRender(std::function<Sequence<int>( Sequence<int> )> sort_, Sequence<int> arr_)
{
  drawArray(arr_);
  auto& sorted = sort_(arr_);
  drawArray(sorted);
}
```

We have now extracted the sorting algorithm into a parameter that _is_ a function. Now we can just run it with a different sort (given that all of them are of the same signature as the function in the parameter, of course):

```cpp
sortRender(sorts::QuickSort, { 1, 2, 3 });
sortRender(sorts::InsertionSort, { 1, 2, 3 });
sortRender(sorts::RadixSort, { 1, 2, 3 });
```

> This is, in fact, what happened with rendering in OpenGL (and other modern rendering systems)! Previously, there was a fixed-pipeline where rendering was done by iterating through set parts that were opaque and inaccessible to the programmer, and we only gave the hardware the **data** with which to draw our geometry. Now, we pass in both data (vertices, etc.) and functions (shaders!) which get inserted into the pipeline just like the `sort_` function above.

> You can also see a similar situation with what our Dagger main loop has done compared to a traditional main loop? Extracting functions (in our case, into systems) grants us more freedom over how we do things, in general.

## Map

We can now imagine a whole world of abstract algorithms that operate on data (let's focus on arrays for starters). For example, look at these three seemingly very different functions:

```cpp
Sequence<int> zeroOut(Sequence<int> in_)
{
  Sequence<int> out;
  for(auto i : in_) out.push_back(0);

  return out;
}

Sequence<int> multByTwo(Sequence<int> in_)
{
  Sequence<int> out;
  for(auto i : in_) out.push_back(2 * i);

  return out;
}

Sequence<String> addIng(Sequence<String> in_)
{
  Sequence<String> out;
  for(auto i : in_) out.push_back(fmt::format("{}ing", i);

  return out;
}
```

We can notice that their type is almost the same (sans the template argument), and their implementation is almost completely the same except that we apply a different transformation to every argument of the input sequence. We can generalize this!

```cpp

template<typename T>
using Mapping = std::function<Sequence<T> (Sequence<T>)>

template<typename T>
Sequence<T> map(Mapping<T> fn_, Sequence<T> in_)
{
  Sequence<T> out;
  for(auto i : in_) out.push(fn_(i));

  return out;
}
```

Now we can realize that the previously very distinct three functions are actually all calls to our generalized function, using nameless (lambda) functions, for which C++ has chosen the obtruse `[](){}` (three monkey) notation. 

> Many other (more civilized) languages simply use an arrow: for example, `x -> 2 * x` would be a function that takes `x` and returns double its value.

```cpp
map([](int n_){ return 0; },      { 1, 2, 3 });                      // => returns { 0, 0, 0 };
map([](int n_){ return 2 * n_; }, { 1, 2, 3 });                      // => returns { 2, 4, 6 };
map([](String n_){ return fmt::format("{}ing", n_); }, 
    { "work", "eat", "sleep" });                                     // => returns { "working", "eating", "sleeping" };
```

> The standard algorithm that does exactly this is called `std::transform`! The regular functional programming name for this is `map`, and usually it is represented as taking a function `fn` and an array `{ a, b, c, d, ... z }` and returning another array `{ fn(a), fn(b), fn(c), fn(d), ..., fn(z) }` in turn **mapping** the function `fn` over the original array. From that standpoint, `transform` seems very vague and unintuitive.

## Reduce

We have seen that many functions can be written using the `map` construct above! Could we do this for **all** functions? Well, no. In short, the first problem appears when we realize that the `map` function always returns a sequence, and that sequence is always of the **same length** as the input. This tells us that something like filtering would be impossible (eg. give me only the even numbers from this array). To bridge that gap, we need to figure out what other function families there are, that aren't `map`! Let's turn our head to the extreme: what if we want to make a single value out of a sequence of values (something like a sequenced `sum`, `product`, etc).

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
```