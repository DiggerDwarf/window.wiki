## Class description :

The descriptive class `Event` can be found in `Event.hpp`.\
Its constructor just initializes the event type to `None`.

The first member is `type`, of type enum `Event::EventType`.\
The second member is an union of information structs.

### The EventType enum
|    Value     |                       Description                          | Info location |
| ------------ | ---------------------------------------------------------- | ------------- |
| None         | Unfilled event                                             | No info       |
| Close        | A window close was <u>requested</u> (close button, Alt+F4) | No info       |
| KeyPress     | A key was pressed                                          | `keyInfo`     |
| KeyRelease   | A key was released                                         | `keyInfo`     |
| MousePress   | A mouse button was pressed                                 | `mouseInfo`   |
| MouseRelease | A mouse button was released                                | `mouseInfo`   |

> [!NOTE]
> You might have noticed I underlined "requested" in the close event. Indeed, this event is still purely informational and does not force you to actually close the window.

### The `keyInfo` structure

This structure is of type `Event::KeyEvent`.

Its one and only member as of writing this is `key`, of type [`Keyboard::Key`](https://github.com/DiggerDwarf/window/wiki/Keyboard)

### The `mouseInfo` structure

This structure is of type `Event::MouseEvent`.

Its first member is `button`, of type [`Mouse::Button`](https://github.com/DiggerDwarf/window/wiki/Mouse).\
Its second member is `position`, of type [`iVec2`](https://github.com/DiggerDwarf/window/wiki/Vector).\
These *should* be pretty self-explanatory.

This type is only to be used to retrieve event from a [`Window`](https://github.com/DiggerDwarf/window/wiki/Window).

## Short example code :

Here is an example of how you would write an event loop and retrieve the data :

```c++
// We need the window for this demo and Window.hpp includes Event.hpp anyways
#define sw_Vector_io
#include <sw/Window.hpp>
#include <iostream>

int main()
{
    sw::Window window(1280, 720, "Event loop demo");

    sw::Event event;

    bool running = true;
    while (running)
    {
        while (window.getEvent(&event))
        {
            switch (event.type)
            {
                case Event::EventType::Close:
                    running = false;
                    break;
                case Event::EventType::MousePress:
                    std::cout << "Clicked at : " << event.mouseInfo.position << '\n';
                    break

                // More event processing

            }
        }
        window.clear();
        window.display();
    }

    window.close();

    return 0;
}
```