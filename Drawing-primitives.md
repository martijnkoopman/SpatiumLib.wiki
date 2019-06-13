Required include for drawing:
```cpp
#include <spatium/gfx2d/Drawing.h>
```

Supported primitives:
* Line
* Circle
* Rectangle
* Bezier curve

**Line**

Draw a red line in an RGB image from coordinates `(20,10)` to `(80,70)`.
```cpp
Image<unsigned char, 3> image(100, 100);
gfx2d::Drawing::drawLine(image, {20, 10}, {80, 70}, {255, 0, 0});
```

**Circle**

Draw a white circle in a grayscale image with center `(50,50)` and radius `20`.
```cpp
Image<unsigned char, 1> image(100, 100);
gfx2d::Drawing::drawCircle(image, {50, 50}, 20, {255});

```

