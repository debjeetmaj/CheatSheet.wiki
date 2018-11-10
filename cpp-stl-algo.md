# C++ STL cheatsheet
## Algorithms
These are special algorithms available to be used with containers.

# Sorting
**sort()** can be used to sort any sequence container.

```
vector<int> v1 = {20, 30, 40, 25, 15}; 
sort(v1.begin(), v1.end());
```

Sort a container of objects in c++ , using a function.

```
bool sortbysec(const pair<int,int> &a, 
              const pair<int,int> &b) 
{ 
    return (a.second < b.second); 
} 
vector<pair<int,int>> v;
sort(v.begin(), v.end(), sortbysec);
```
# Heap
Default implementation of heap function is a max heap.
We can use following functions to transform containers to a heap data structure.

1. **make_heap()** : transforms a constainer into heap.
2. **push_heap()** : inserts the last element of container in heap and increases the heap size by one.
3. **pop_heap()**  : deletes the maximum element from heap and adds it to last.
4. **sort_heap()** : sorts the heapified container, container is no longer a heap.
5. **is_heap()**   : checks if container is heap or not. 

```
#include<iostream> 
#include<algorithm> // for heap operations 
using namespace std; 
int main() 
{ 
      
    // Initializing a vector 
    vector<int> v1 = {20, 30, 40, 25, 15}; 
      
    // Converting vector into a heap 
    // using make_heap() 
    make_heap(v1.begin(), v1.end()); 
      
    // Displaying the maximum element of heap 
    // using front() 
    cout << v1.front() << endl; // prints 40

    v1.push_back(100);
    push_heap(v1.begin(), v1.end()); // heapify the container 

    cout << v1.front() << endl; // prints 100

    pop_heap(v1.begin(), v1.end()); // decreases the heap size and move last element to end
    cout << v1.pop_back() << endl; // prints 100

    cout << v1.front() << endl; //print 40
      
    return 0; 
} 
```

