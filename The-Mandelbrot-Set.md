*You need to know what complex numbers are before continuing reading this*

The Mandelbrot Set is defined as the set of complex numbers c that, when iterating for z = z^2 + c remains bounded, i.e. not exploding towards infinity.

This is actually just one of the Manelbrot Sets. Another one is z = z^3 + c, or z = z^4 + c, or z = z^5 + c, you get the idea.

To draw this, you use a computer program, generally a shader. Obviously, a computer cannot iterate infinite times, so you must give it a number of iterations. 
Then, if the complex number (a pixel from the screen) has remained bounded, that number is part of the set, and gets a colour, for example black.

When you draw this, you can see a cardioid, and some circles tangent to one another. This looks kinda boring, black over white and the points which are part of the set can be grouped in very tiny dots on the screen, so tiny you can't even see them correctly.

Beauty comes after we solve the problem of needing to see those numbers better. For  that, we will assing a different colour to each number outside the set depending on how many iterations they took to get really big and out of bound. When we do this we can get some extra information, such as how fast some numbers diverged towards infinity (got huge). And this extra information looks very very VERY beautiful, sometimes natural and organic, sometimes mathematical and simple, all the times beautiful.

It turns out that the Mandelbrot Set has infinitely small details, and infinite recursive self-similarity at different scales. It has infinite perimeter but finite surface; it can be enclosed within a circle of radius 2. It is a fractal. The number of dimensions of the Mandelbrot Set is unknown.