The following is paraphrased from this [blog](http://eli.thegreenplace.net/2011/12/15/understanding-lvalues-and-rvalues-in-c-and-c)

**Motivation**: lvalues and rvalues may not appear often in c programming until times inconvenient.

**Simplification**: lvalues (locator values) represent a addressable place in memory, rvalues are everything else.

Here are some examples:

***

```cpp
int& foo ()
{
    return 2;
}

int main (void)
{
    foo() = 2;
}
``` 
`foo` returns `int&` which is a reference to `2` which is a rvalue. So you're returning a reference to an rvalue which doesn't live in memory and cannot be assigned to.

If instead of `2`, `foo()` returned a reference to some `g_var = 2;`, then we'd be returning a reference to an lvalue, which does live in memory and can be assigned to.

***
lvalues can be implicitly converted to rvalues:
```cpp
int a = 1;     // a is an lvalue
int b = 2;     // b is an lvalue
int c = a + b; // + needs rvalues, so a and b are converted to rvalues
               // and an rvalue is returned
```
lvalues can also be explicitly derived from rvalues using the `*` operator.

rvalues can also be explicitly obtained from lvalues using the `&` operator.

***

The following is paraphrased from this [blog](http://www.bogotobogo.com/cplusplus/cplusplus11.php)

rvalue references contradict the rules described above. For example,
```cpp
void print(std::string const& s)
{
    std::cout << s << std::endl;
}
print("implicit conversion");  // creates temporary std::string object

```