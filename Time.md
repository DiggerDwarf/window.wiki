### Class description :

The library contains a `Time` class, importable from `Clock.hpp`.

The class has no public members.

Its default constructor returns a time of zero.\
Additionally, you can use `Time::fromSeconds` and `Time::fromMicroseconds` to create `Time` objets from floating point seconds or integer microseconds.

Addition and substraction have been defined.

You can get back the numeric value of a `Time` object by using the methods `asSeconds` and `asMicroseconds`.

`Time` objects are mostly used by [`Clock`](https://github.com/DiggerDwarf/window/wiki/Clock) objects.

### Short example code :

```c++
#include <sw/Clock.hpp>

int main()
{
    sw::Time time = sw::Time::fromSeconds(3.4);

    time += sw::Time::fromMicroseconds(6543);

    long long micros = time.asMicroseconds();

    return 0;
}
```