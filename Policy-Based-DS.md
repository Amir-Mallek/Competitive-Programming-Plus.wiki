# Template

```cpp
#include <ext/pb_ds/assoc_container.hpp>
#include <ext/pb_ds/tree_policy.hpp>

using namespace __gnu_pbds;

template<class T> using ordered_set = 
tree<
		T,
		null_type, 
		less<T>, 
		rb_tree_tag, 
		tree_order_statistics_node_update
>;

template<class T> using ordered_multiset = 
tree<
	T, 
	null_type, 
	less_equal<T>, 
	rb_tree_tag, 
	tree_order_statistics_node_update
>;

```

- `ordered_set` maintains sorted unique elements in ascending order using `less` comparison.
- `ordered_multiset` allows duplicates using a `less_equal` comparison, preserving the sorted order.

# Usage

- `order_of_key(k)`: Gives the count of elements smaller strictly than `k`. — O(log n)
- `find_by_order(k)`:  Returns  the  iterator  for  the  `k` th  element   ( use  `k = 0`  for  the  first element) O(log n)
- `ss.erase(ss.find_by_order(ss.order_of_key(x)));`: To remove an element in a multiset, you must delete it using **iterators**

# Important Notes

- This modification `greater` allows sorting elements in descending order for set or multiset.

```cpp
template<class T> using ordered_set = 
tree<T, null_type, greater<T>, rb_tree_tag, tree_order_statistics_node_update>;

template<class T> using ordered_multiset = 
tree<T, null_type, greater_equal<T>, rb_tree_tag, tree_order_statistics_node_update>;
```

- To swap two policy-based data structures a and b in $\mathcal{O}(1)$ time, use `a.swap(b)` instead. Note that for standard library data structures, `swap(a,b)` is equivalent to `a.swap(b)` .