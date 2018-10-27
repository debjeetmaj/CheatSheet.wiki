# C++ STL cheatsheet
## Containers
There are three types of container classes in STL, namely

1. **Sequence Containers**      : These maintain the sequence of insertion of elements. eg. deque, array, list, vector, etc.
2. **Associative Containers**   : Associative containers automatically sort the input,when inserted using some comparator. Eg. set, multiset, map, multimap, etc.
3. **Container Adapters**       : Special predefined containers for specific usage. eg. stack,queue, priority_queue, etc.

### [Vector](http://www.cplusplus.com/reference/vector/vector/)
a dynamic array, which resized when more memory is needed

### [Deque](http://www.cplusplus.com/reference/deque/deque/)
A double ended queue that can grow from both ends, implemented using a dynamic array.
```
#include<deque>
int main(){
    deque<int> dq;
    
    dq.push_back(3); // 3
    dq.push_front(4); // 4 3
    dq.push_back(5); // 4 3 5
    dq.push_back(6); // 4 3 5 6
    dq.push_front(6); // 6 4 3 5 6

    dq.pop_back(); // 6 4 3 5
    dq.pop_front(); // 4 3 5
    
    //random access is possible in O(1)
    cout << dq[1] ; // 3 
}
```

### [List](http://www.cplusplus.com/reference/list/list/)
A double ended linked list 

### [Set](http://www.cplusplus.com/reference/set/set/)
The set is ordered according to the keys, not their absolute position in container. The elements follow a strict ordering at all times. Therefore the keys are unique.

It is implemented as a balanced binary search tree \(a red black tree\), therefore guarantees O(log n) insertion, deletion, search.
```
#include<set>
int main(){
    set<int> s;
    s.insert(2);
    s.insert(10);
    s.insert(12); 

    // returns iterators to respective search
    s.find(11); //returns end()
    s.lower_bound(11); // returns 12 (least element >= search item )
    s.upper_bound(2); // returns 10 (least element > search item)
    s.count(2); // returns 1 if item in set else 0 

    // deletion ,specify position using iterators
    s.erase(s.find(2)); //deletes 2
}
```

### [Map](http://www.cplusplus.com/reference/map/map/)
Similar to set, it is a balanced BST but elements are key value pairs. The ordering is again on keys.
```
#include<map>
int main(){
    map<int,int> m;
    //insert 
    m[1]=3;
    m[5]=4;
    m[8]=4;

    //search
    map<int,int>::iterator i= m.lower_bound(6); //returns iterator to (8,4)
    cout << i->first << " " << i->second; // accessing the iterator
}
```

Storing objects as a key when objects do not have operator< overloaded. 
The comparator if passed overrides the operator< if defined.
```
#include<bits/stdc++.h>
using namespace std;

// custom comparator object can be passed to any associative comparator, with pair<in,int> as key
// here pair<int,int> stores an interval (lhs,rhs)
struct Compare{
    bool operator()(const pair<int,int>& a,const pair<int,int>& b) const{
        return a.second < b.first;
    }
};

typedef map<pair<int,int>,long,Compare> mymap;
int main(){
    int n;
    cin >> n;
    //map stores non-overlapping intervals
    mymap m;
    for(int i=0;i<n;i++){
        int a,b;
        cin >> a >> b;
        m[make_pair(a,b)]=0;
    }
    cout << m.size()<<endl;
    
    for(mymap::iterator i= m.begin(); i!=m.end(); i++)
    {
        pair<int,int> p = i->first;
        cout << p.first << " "<< p.second << endl;
    }

    int a;
    cout << "Enter a search item : ";
    cin >> a;
    mymap::iterator i=m.lower_bound(make_pair(a,a));
    if(i!=m.end()){
        pair<int,int> p = i->first;
        cout << p.first << " " << p.second << endl;
    }
}

```


## Iterators
Every container class can be traversed using a iterator, without worrying about the order of container classes.

An iterator points to an object in the container.

It is done using following overloaded operators

1. **Operator++** : increment to next member
2. **Operator--** : increment to previous member
3. **Operator*** : derefernce the object, pointed by the iterator
4. **Operator==** : compare two iterators point to the same element
5. **Operator=**  : assign the iterator 

Apart from operators each container has some special methods that return some special iterators

1. **begin()**  : points to the first element of container
2. **end()**    : points to next to last element of container
3. **cbegin()** : readonly begin
4. **cend()**   : readonly end
5. **rbegin()** : Return reverse iterator to reverse beginning
6. **rend()**   : Return reverse iterator to reverse end

iterators are declared as container::iterator or container::const_iterator(readonly)


```
// iterator declaration syntax
// the reverseArray function below.
vector<int> reverseArray(vector<int> a) {
    vector<int> b ;
    for(vector<int>::reverse_iterator rit = a.rbegin(); rit!=a.rend();++rit){
        b.push_back(*rit);    
    }
    return b;
}
```


## Algorithms
These are special algorithms available to be used with containers.