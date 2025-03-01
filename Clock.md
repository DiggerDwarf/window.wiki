### Class description :

The library provides the class `Clock`, importable from `Clock.hpp`, for high precision timing.

The only constructor is the default one, which starts the clock.

There are no public class members.

You can use the `getElapsed` method to retrieve a [`Time`](https://github.com/DiggerDwarf/window/wiki/Time) object representing the time since the clock was started.\
You can also use `restart` to, well, restart the clock. This also returns a `Time` object.

### Short example code :

```c++
#include <sw/Clock.hpp>

int main()
{
    sw::Clock clock;

    // Some piece of code

    sw::Time elapsed = clock.getElapsed();

    // Or perhaps in a loop

    bool running = true;
    while (running)
    {
        float deltaTime = clock.restart().asSeconds()

        // Do something
    }

    return 0;
}

```
