# Documentation or the Color class

The library contains a color class, importable from `Color.hpp`.

The class Is simply called `Color`.

The members or this class are four `uint8_t` (byte) called `r`, `g`, `b` and `a`.\
These respectively represent the red, green and blue components of the color as well as its transparency.

The constructor defines these components individually. It has the default values `r = 0`, `g = 0`, `b = 0` and `a = 255`.

Addition and substraction are defined component-wise explicitly.\
Multiplication is defined component-wise as `(a * b) / 255`.\
Scalar multiplication and division is also defined.\
These operators keep the values in the 0-255 range to prevent overflow.

No printing methods are defined.

Class constants for basic have been defined. Those colors are black, white, red, green, blue, yellow, magenta, cyan, and transparent.

### Short example code :

```c++
#include <sw/Color.hpp>

int main()
{
    sw::Color color(45, 123, 98);

    color *= 2;

    color = sw::Color::Magenta - color;

    color.a = 127;

    color *= sw::Color::Red
}

```


