This gathers a list of common idioms used in C++ template based applications
(from Andrew Sutton dissertation and other sources)

## Functor
Problem: given a array, and we want to check if it is ordered according to some external policy

```c++
int a = {5, 4, 3, 2, 1};
assert(is_sorted(a, a + 5, <plugable_policy>)); 
```
To achieve this, we can turn plugable_policy into different template classes
```c++
template<typename T>
struct sort_policy {
  bool operator(T x, T y) const { return false;}
}
template<typename T>
struct greater {
 bool operator()(T x, T y) const {
 return x > y;
 }
};
```
## Type Traits
To evaluate some properties of a type (at compiled time) or relate between different types
Type traits are often implemented as template metafunction
Problem: write a function to check if two types are the same
```c++
template<typename T, typename U>
struct is_same {
 static constexpr bool value = false;
};
template<typename T>
struct is_same<T, T> {
 static constexpr bool value = true;
};
```
Problem: determine return type of function
```c++
template<typename F>
struct result_of {
 typedef F::result_type type;
};
template<typename R, typename... Args>
struct result_of<R(Args...)> {
 typedef R type;
};
```
## Trait classes
to decouple types used in implementation 
Problem: iterator_trait implementation
```c++
template<typename Iter>
struct iterator_traits {
 typedef typename Iter::value_type value_type;
 typedef typename Itera::difference_type difference_type;
 typedef typename Iter::reference reference;
};
template<typename T>
struct iterator_traits<T*> {
 typedef T value_type;
 typedef ptrdiff_t difference_type;
 typedef T& reference;
};
```
## Tag classes for hierarchy
To provide a tag hierarchy
```c++
struct input_iterator_tag { };
struct forward_iterator_tag : iterator_tag { };
struct bidirectional_iterator_tag
 : bidirectional_iterator_tag
{ };
struct random_access_iterator_tag
 : bidirectional_iterator_tag
{ };
template<typename T>
struct iterator_category {
 typedef typename T::category type;
};
template<typename T>
struct iterator_category<T*> {
typedef random_access_iterator_tag type;
};
```
## Tag Dispatch
Use tag hierarchy in combination with function overloading 
```c++
template<typename Iter>
typename iterator_traits<Iter>::difference_type
size_t do_distance(Iter f, Iter l, iterator_tag) {
 typename iterator_traits<Iter>::difference_type n = 0;
 for( ; f != l; ++f, ++n);
 return n;
}
template<typename Iter>
typename iterator_traits<Iter>::difference_type
do_distance(Iter f, Iter l, random_access_iterator_tag) {
 return l – f;
}
template<typename Iter>
size_t distance(Iter f, Iter l) {
 typedef typename iterator_category<Iter>::type Category;
 return do_distance(f, l, Category());
}
```
## SFINAE trick

Problem: Check if a type T has a member name swap
Use a variadic function as the least preferable overload
```c++
template<typename T>
auto member_swap(T& x, T& y) -> decltype(x.swap(y));
lookup_failure member_swap(...);
template<typename T>
struct member_swap_result {
 typedef decltype(
 member_swap(declval<T&>(), declval<T&>())
 ) type;
};
template<typename T>
struct has_member_swap {
 static constexpr bool value = !is_same<
 typename member_swap_result<T>::type, lookup_failure
 >::value;
};
```
## Partial Template Definition

```c++
template<typename Tag, typename Value>
struct container_gen { };
template<typename Value>
struct container_gen<vecS, Value> {
 typedef std::vector<Value> type;
};
template<typename Value>
struct container_gen<listS, Value> {
 typedef std::list<Value> type;
};
```
## Concept controlled polymorphism 
Problem: Based on a predicate, we want to use a particular type 
The type can be defined again in a nested template class

```c++
template<bool, typename T = void>
struct enable_if_c {
 typedef T type;
};
template<typename T>
struct enable_if_c<false, T>
{ };
template<typename Pred, typename T = void>
struct enable_if
 : enable_if_c<Pred::value, T>
{ };
```

## Template Metaprogramming

Often start from building the basic constructs for templates 

An example of bool template

```c++
template<bool Value>
struct bool_ {
 typedef bool_<Value> type;
 static constexpr bool value = Value;
};
typedef bool_<true> true_;
typedef bool_<false> false_;
```

## Mixins
Example of archetypes in Boost to verify against type and allow composition such as copy_ctor_arch<def_ctor_arch<>>
```c++
template<typename Base = null_arch>
struct def_ctor_arch : Base {
 def_ctor_archetype();
};
template<typename Base = null_archetype>
struct copy_ctor_arch : Base {
 copy_ctor_arch(copy_ctor_arch const&);
}; 
```

## Curiously Recurring Template Pattern

```c++
template<typename Derived, typename Value>
class iterator_facde {
 typedef Value value_type;
 typedef Value& reference;
 typedef Value* pointer;
 Derived* self() {
 return static_cast<Derived*>(this);
 }
 Derived& operator++() {
 self()->increment();
 return *self();
 }
 reference operator*() {
 return self()->dereference();
 }
 pointer operator->() {
 return &(self()->dereference());
 }
};
```



