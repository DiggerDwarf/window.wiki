# Documentation of the Vector classes

The library contains three vector class templates, importable from `Vector.hpp`.

These classes are `Vec2`, `Vec3` and `Vec4` containing the appropriate number of components of the type specified by the template.\
Note that shortcuts for the types `float`, `int` and `unsigned` have been made and can be accessed by prefixing the class name by `f`, `i` or `u` respectively.

The member of those classes are named `x`, `y`, `z` and `w`.

The default constructor initializes all of the to the type's default value.\
There is another constructor to initialize all members to the same value.\
The last constructor specifies all values manually.

You can also static cast from one component type to an other directly, allowing implicit conversions.

Addition, substraction, multiplication and division among vectors have been defined component-wise.\
Scalar multiplication and divison have also been defined.

You can define `sw_Vector_io` beforehand to get functions to insert Vectors in out streams.

### Short example code :

```c++
#define sw_Vector_io
#include <sw/Vector.hpp>
#include <iostream>

int main()
{
    sw::fVec3 vector_1(3.14);
    
    sw::Vec3<short> vector_2(1, 2, 3);

    vector_1 += vector_2;

    vector_1.y = -7;

    std::cout << vector_1 << std::endl;

    return 0;
}
```
```
<4.14, -7, 6.14>
```





