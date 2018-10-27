# Important c++ points
Good Links

[Learncpp](http://www.learncpp.com)

## Header Files

### 1. Header Guard

Prevents re-inclusion of the same header file from the same file
```
// This is start of the header guard.  ADD_H can be any unique name.
// By convention, we use the name of the header file.
#ifndef ADD_H
#define ADD_H
 
// This is the content of the .h file, which is where the declarations go
int add(int x, int y); // function prototype for add.h -- don't forget the semicolon!
 
// This is the end of the header guard
#endif
```
### 2. Angular vs quotes
```
#include <iostream>
#include "add.h"
```
Here the header file in angular bracket are located in system directories and one in quotes is either in current directory or any include paths specified.

### 3. Headers with *.h* and without
They are the same but one without *.h* extension have everything defined in **namespace std**. So they should be used over there *.h* counterpart.

*.h* extensions are kept for backward compatibility purposes
```
#include <stdio.h> // historic header
#include <cstdio>  // same as above with namespace declaration
```
## Variables

### 1. Initialization
```
int a = 5; // copy initialization
int b(16); // direct initialization
int c{17}; // uniform initialization c++11 std
```
Direct initialization is supposed to be better (TODO :Why ?)
### 2. Integers

Following integer types are present but their size is compiler dependent
>char, short, int , long ,long long(added in c++11)

c99 introduced fixed width integers and c++11 has adopted it, they are available in *stdint.h* & cstdint respectively
```
int8_t,int16_t, int32_t, int64_t
uint8_t,uint16_t, uint32_t, uint64_t
```
## Literals
### Runtime and compile time constants
```
constexpr int a = 15+17; // compile time constant
int b;
cin >> b;
const int c = b*100; //runtime constant
```
*constexpr introduced in c++11 for disambiguation purposes only*

## Linkage

### 1. Internal(*static*) & External (*extern*) linkage 
The scope of any variable is given by the block where they are declared.

The variables with internal linkage can be used wherever in the file but not outside.

The variables wih external linkage can be used in other files as well.

```
static int a(10); //if globally declared can be used anywhere within the file.
extern int b; //forward declaration for var b.

static const int c; //error forward declaration not allowed they must be initialized
extern const int d; //allowed but must be initialized in some other file
// global constants
//method 1
//header constants.h
const double PI(3.14);
//usage any.cpp
#include "constants.h"  //contents of constants.h are copied, so each cpp file would have a separate copy of the constants
//method 2
//file constants.cpp
extern const double PI(3.14); //a global const has internal linkage by default, so extern required
//usage any.cpp 
extern const double PI; //PI has single translational memory in all such usages
```
I feel method 2 is better, [stackoverflow discussion](http://stackoverflow.com/questions/2268749/defining-global-constant-in-c)

## auto keyword
all variables locally defined are implicitly **auto**, so auto keyword had not much use.
c++11 has special meaning to **auto** keyword, i.e., automatic type deduction
```
auto a = 5 + 3; // a is automatically int type
//my most useful usecase
vector<int> c {2,3};
//very useful when vector stores complicated data types
for(auto i: c) // for each loop present in c++11 and above
{
	cout << i <<" ";
}

```
## Functions
### inline functions


