### cpp tour
[Chapter 2](https://isocpp.org/images/uploads/2-Tour-Basics.pdf)
* ```constexpr``` (cpp11) basically a function that will resolve to const at compile time. [stack overflow](https://stackoverflow.com/questions/4748083/when-should-you-use-constexpr-capability-in-c11)
* range for loop (cpp11):
```cpp
int v[] = {0,1,2,3];
for (auto x in v)
    std::cout << x << " ";

for (auto x in {10,12,14})
    std::cout << x << " ";
```
We can also use references, that way, v doesn't get copied into x.
```cpp
for (auto &x in {9,8,5})
    std::cout << ++x << " ";
```
* ```nullptr``` (cpp11): a replacement for null pointer checks against 0 or NULL. All pointer types share ```nullptr```
* ```nullptr_t``` (cpp11): it can be it's own type, using it as a parameter means you must pass in an empty pointer
* ```enumerations``` (cpp11): a replacement for c enums [cprogramming post](http://www.cprogramming.com/c++11/c++11-nullptr-strongly-typed-enum-class.html)
    * cons of c enum:
        * they were just ints so anything could be compared to anything (traffic colours compared to cars)
        * couldn't reuse names
    * pros of cpp enum class:
        * you can forward declare enum class, useful for laying out code however you wish
        * you can use which ever size you wish
        ```cpp
        // we only have three colors, so no need for ints!
        enum class Colors : char { RED = 1, GREEN = 2, BLUE = 3 };
        // superior control of size for compatibility across platforms
        #include <cstdint>
        enum class Colors : std::int8_t { RED = 1, GREEN = 2, BLUE = 3 }; 
* namespaces: some declarations belong together and their names shouldn't clash with other names (for instance, you could reuse the name "main" for your own user defined type:
```cpp
namespace blep {
class complex { };
complex sqrt(complex);
int main(); // whoaa
}

int blep::main()
{
    printf("blep\n");
}

int main (void)
{
    return blep::main();
}
```

You can qualify the namespace name with ```::``` or you can use the keyword ```using```

* static asserts: an assert that fires at compile time


