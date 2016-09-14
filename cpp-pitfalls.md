#C++ Pitfalls

##Reading a string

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

###Solution
this line removes extranneous newlines
```
std::cin.ignore(32767, '\n'); // ignore up to 32767 characters until a \\n is removed
```



