# Object Oriented programming

Classes in c++ provide us a mechanism with object oriented programming
## 1. Classes good Practice
Name of the class should begin by capital.

Unless required explicitly make all data members private and methods public.

Use **access functions(setters/getters)** to access private data members, this way u can impose constraints on the access to your data members.
```
#include<cassert>
class Color{
	int r,g,b; // private by default
	//default constructor is automatically added by compiler
	public :
	void setRed(int r){
		//Integrity Check
		assert(r<=255 && r>=0); //checks can be added while accessing our private data
		this->r = r;
	} 
	int getRed(){return r;}
	//...other access functions


}; //Do not miss this semi-colon
```
## 2. Constructors
Compiler adds a default constructor automatically only if any kind of constructor is not explicitly provided.

Constructors are good for initialization purposes, so keep your init code here.

If all your data members are public then for initialization purpose, writing a constructor not required.
```
class Color{
	public :
	int r,g,b;
};

int main(){
	Color b = {2,3,4}; // initialization list
	Color c {2,4,3}; // uniform initialization c++11
}
```
### Smartly create constructors
```
class Color{
	int r,g,b;
	Color(int r=0,int g=0;int b=0){
		this->r = r; 
		this->g = g; //all are assignment
		this->b = b;
	}
};
int main(){
	Color background(); // rgb as (0,0,0)
	Color foreground(1,233) //rgb as (1,233,0)
}

```
Without the default values we would require multiple constructors, but here one does the trick.

### Constructor member initializer list(c++11)
Initialization are preferred over assignment, below constructor is prefferrable
```
class Color{
	int red,green,blue;
	Color(int r=0,int g=0;int b=0) : red {r},green {g},blue {b} //uniform initialize the members
	{}
};
```
### Non-static member initialization
```
class Box{
	double l=1,b=1,h=1; //can be initialized here itself
}
```
## 3. Destructors

Called when the object is detroyed, i.e., when you delete it
