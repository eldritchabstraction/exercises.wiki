[Chapter 3](https://isocpp.org/images/uploads/3-Tour-Abstr.pdf)

There are 3 important kinds of classes cpp supports:
* concrete
* abstract
* classes in class hierarchies

### Concrete Types

* user defined types that behave like built-in types e.x. complex number class: a pair of doubles with a bunch of new interfaces for adding them or returning them
* container: a class that holds a bunch of somethings 

**eldr: below, they initialize a double * with a call to new double[s], wild**

```cpp
class Vector {
private:
    double ∗ elem;   // elem points to an array of sz doubles
    int sz;
public:
    Vector(int s) :elem{new double[s]}, sz{s} // eldr: look at this usage of initializer list
    {
        // initialize elements
        for (int i=0;i<s; ++i) elem[i]=0;
    }
    Vector() { delete[] elem; }
    // destructor: release resources
    double& operator[](int i);
    int size() const;
}
```

### Abstract Types
* a type that insulates a user from implementation details
* `virtual` means that "this method may be redefined in a later derived class
* `=0` means pure virtual which means the derived class must define operator []() and member size()

This class is similar to vector, but much more abstract
```cpp
class Container {
public:
    virtual double& operator[](int) = 0; // pure virtual function
    virtual int size() const = 0; // const member function
    virtual  ̃Container() {} // destructor
};
```
* if we use container like this:
```cpp
void use(Container& c)
{
    const int sz = c.size();
    for (int i=0; i<sz; ++i)
        cout << c[i] << ’\n’;
}
```
* note how use doesn't bother with how c's []() and size() functions are implemented this class is known as polymorphic

