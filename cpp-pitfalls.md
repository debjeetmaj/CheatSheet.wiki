# C++ Pitfalls

## Reading a string

When we are reading a string with getline() and previously have read a numeric by cin, we may come accross some trouble.

```
int n;
std::cin >> n;
std::string name;
getline(std::cin,name);
cout<<n <<" "<<name<<endl;
-------------------------------------
Input:
12
Debjeet Majumdar
-------------------------------------
Output:
12

-------------------------------------
```
std::cin when reading the numeric leaves the newline in buffer, causing the getline to take the '\\n' 

### Solution
this line removes extranneous newlines
```
std::cin.ignore(32767, '\n'); // ignore up to 32767 characters until a \\n is removed
```

## Declaring a pointer
```
int* a,b; // here a is a int pointer b is an int variable
int *c,*d; // both c and d are int pointers,good practice is to place the * near the variable
```
People often use statement one to get result of statement two.

## Pointers and const
### 1. Pointers to const
```
const int a{5};
int b{10};
int *c = &a; //compiler error cannot convert const int* to int*
const int *d=&b; //valid const int* can hold a non const value
*d = 11; //illegal d is const int*
```
### 2. Constant Pointers
```
int a {10},c{20};
int *const b=&a; // constant pointer, it will point to same location always
b = &c; // illegal
```
ofcourse a constant pointer can point to a constant , whereby neither the value nor the pointer can be changed
```
const int a{100};
int *const b=&a;
```

## References
They are alias to the variables, but are always of const type, i.e., const pointers with implicit dereferencing
```
int a{10},c{20};
int &d; //not allowed
int &b=a;
b = c; //both b which is a is assigned valueof c, no reference changed
```
references should be preffered over pointers if both can be exchangebly used

## Constructors which share code
```
class Bar{
	int a;
	Bar(){
		//code performs x task	
	}
	Bar(int x){
		//x task required lemme call Bar()
		Bar() // compiles but does not work as expected(before c++11)
		//code performs y task
	}
};
```
TODO:But why does it not work?

### Solution 1
```
class Bar{
	int a;
	void x(){
		//code performs x task	
	}
	Bar(){
		x();
	}
	Bar(int x){
		x();
		//code performs y task
	}
};
```
### Solution 2(c++11)
```
class Bar{
	int a;
	Bar(){
		//code performs x task	
	}
	Bar(int x) : Bar(){
		//code performs y task
	}
};
```
