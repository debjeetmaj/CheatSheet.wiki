#Important c++ points
Good Links
[Learncpp] (http://www.learncpp.com)
##Header Files
###1. Header Guard
Disallows re-inclusion of the same header file from the same file
```
// This is start of the header guard.  ADD_H can be any unique name.  By convention, we use the name of the header file.
#ifndef ADD_H
#define ADD_H
 
// This is the content of the .h file, which is where the declarations go
int add(int x, int y); // function prototype for add.h -- don't forget the semicolon!
 
// This is the end of the header guard
#endif
```
###2. angular vs quotes
```
#include <iostream>
#include "add.h"
```
here the header file in angular bracket are located in system directories and one in quotes is either in current directory or any include paths specified.

##Variables
###1. Initialization
```
int a = 5; // copy initialization
int b(16); // direct initialization
int c{17}; // uniform initialization c++11 std
```
Direct initialization is supposed to be better (TODO :Why ?)
###2. Integers
Following integer types are present but their size is compiler dependent
>char, short, int , long ,long long(added in c++11)

c99 introduced fixed width integers and c++11 has adopted it, they are available in *stdint.h* & cstdint respectively
> int8_t,int16_t, int32_t, int64_t
> uint8_t,uint16_t, uint32_t, uint64_t

##Literals
### Runtime and compile time constants
```
constexpr int a = 15+17; // compile time constant
int b;
cin >> b;
const int c = b*100; //runtime constant
```
*constexpr introduced in c++11 for disambiguation purposes only*

