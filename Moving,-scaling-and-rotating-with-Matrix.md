In this part, we'll learn how to move, rotate and scale using `Matrix` and how to manipulate geometry primitives.

## Geometry

First, we'll learn how to manipulate geometry primitives as it's very important for pretty much everything. If you're not familiar with the mathematical notion of a vector, I strongly suggest you [study that first](https://en.wikipedia.org/wiki/Euclidean_vector).

Every solid game library comes with a set of types that represent geometry primitives, such as vectors, rectangles, and so on. Pixel is no exception. Pixel comes with 3 major geometry primitives:

- Vector, [pixel.Vec](https://godoc.org/github.com/faiface/pixel#Vec). Positions, movements (translations), velocities, accelerations, and so on.
- Rectangle, [pixel.Rect](https://godoc.org/github.com/faiface/pixel#Rect). Mainly picture frames (portions for sprites) and bounds.
- Matrix, [pixel.Matrix](https://godoc.org/github.com/faiface/pixel#Matrix). All kinds of linear transformations: movements, rotations, scaling.

Each one of these primitives is implemented to be very flexible, as well as easy to use. Let's take a look at each one of them!

## Vector

Pixel being a 2D game library, vector in Pixel is a 2D vector with two coordinates: X and Y. If you take a look at the documentation of [pixel.Vec](https://godoc.org/github.com/faiface/pixel#Vec), you'll notice that it's implemented quite unusually as a complex number (a number with real and imaginary components).

```go
type Vec complex128
```

If you don't know anything about complex numbers, don't worry. This implementation comes with major benefits. Since complex numbers are first-class citizens in Go with support of addition and subtraction using standard operators, the same is now possible with vectors in Pixel. To create a vector, use [pixel.V](https://godoc.org/github.com/faiface/pixel#V) constructor.

```go
u := pixel.V(2.7, 5)
v := pixel.V(10, 3.14)
w := u + v
fmt.Println(w.X()) // 12.7
```

First two lines construct two 2D vectors with X and Y coordinates (2.7, 5) and (10, 3.14) respectively. The third line is interesting. Go does not support operator overloading, but since `pixel.Vec` is implemented as `complex128`, addition can be done naturally through the + operator. That's neat. We can subtract vectors too.

```go
fmt.Println(w - v) // prints Vec(2.7, 5)
```

Multiplying vectors is trickier though. Doing `u * v` produces a complex number product of the two vectors, which is almost never what we want. Multiplying by a `float64` like `u * c`, where `c` is a `float64` variable is also not possible, because Go is a strictly typed language. For these tasks, Pixel provides two methods: [Vec.Scaled](https://godoc.org/github.com/faiface/pixel#Vec.Scaled) and [Vec.ScaledXY](https://godoc.org/github.com/faiface/pixel#Vec.ScaledXY).

```go
u := pixel.V(2, 1)
v := u.Scaled(10)  // (20, 10)
w := u.ScaledXY(v) // (40, 10)
```

`Scaled` multiplies by a `float64` scalar, `ScaledXY` multiplies by another vector, component-wise (X with X, Y with Y).

Constructing a zero vector (0, 0) is surprisingly easy due to Go's constant semantics. It can be expressed as a simple `0`.

```go
u := pixel.V(0, 0)
u = 0 // u is unchanged, 0 is equivalent to pixel.V(0, 0)
```

Pixel also provides several methods for dealing with the individual X and Y components of a vector. Check out the documentation, here are some of them.

```go
u := pixel.V(0, 0)
u += pixel.X(10)
u -= pixel.Y(10)
fmt.Println(u) // prints Vec(10, -10)
u = u.WithX(5)
fmt.Println(u) // prints Vec(5, -10)
```

Rotating, uniting, doting, crossing and so on is all available too.

## Rectangle

Rectangles are very simple. The [pixel.Rect](https://godoc.org/github.com/faiface/pixel#Rect) type is defined like this.

```go
type Rect struct {
	Min, Max Vec
}
```

It has a `Min` and a `Max` component. `Min` is the position of the lower-left corner of the rectangle and `Max` is the position of the upper-right corner of the rectangle. The sides of the rectangle are always parallel with the X and Y axes.

To create a rectangle, use [pixel.R](https://godoc.org/github.com/faiface/pixel#R) constructor.

```go
rect := pixel.R(1, 1, 7, 7)
```

Variable `rect` now contains a rectangle, which is a square with the lower-left corner at (1, 1) and the upper-right corner at (7, 7). The width and height of `rect` are both 6.

```go
fmt.Println(rect.W(), rect.H()) // 6 6
fmt.Println(rect.Size())        // Vec(6, 6)
```

To get the center of a rectangle, use [rect.Center](https://godoc.org/github.com/faiface/pixel#Rect.Center) method. To move a rectangle by a vector, use [rect.Moved](https://godoc.org/github.com/faiface/pixel#Rect.Moved) method.

```go
fmt.Println(rect.Center())             // Vec(4, 4)
fmt.Println(rect.Moved(pixel.V(4, 10)) // Rect(5, 11, 11, 17)
```

Rectangles also support resizing (implemented kinda cool) and a few other methods. Check out the docs.

## Matrix

Probably the most interesting out of all of the geometry primitives is the matrix. The [pixel.Matrix](https://godoc.org/github.com/faiface/pixel#Matrix) type is defined like this.

```go
type Matrix [9]float64
```

That definition hints the truth, it really is a 3x3 algebraic matrix. But don't worry, no algebra here. Working with matrices is very easy and convenient in Pixel. But, why learn it all by listing a bunch of methods and describing them? Let's code and see for ourselves!

## Back to the code

We'll continue where we left off in the [previous part](https://github.com/faiface/pixel/wiki/Drawing-a-Sprite).

```go
package main

import (
	"image"
	"os"

	_ "image/png"

	"github.com/faiface/pixel"
	"github.com/faiface/pixel/pixelgl"
	"golang.org/x/image/colornames"
)

func loadPicture(path string) (pixel.Picture, error) {
	file, err := os.Open(path)
	if err != nil {
		return nil, err
	}
	defer file.Close()
	img, _, err := image.Decode(file)
	if err != nil {
		return nil, err
	}
	return pixel.PictureDataFromImage(img), nil
}

func run() {
	cfg := pixelgl.WindowConfig{
		Title:  "Pixel Rocks!",
		Bounds: pixel.R(0, 0, 1024, 768),
		VSync:  true,
	}
	win, err := pixelgl.NewWindow(cfg)
	if err != nil {
		panic(err)
	}

	pic, err := loadPicture("hiking.png")
	if err != nil {
		panic(err)
	}

	sprite := pixel.NewSprite(pic, pic.Bounds())

	win.Clear(colornames.Greenyellow)

	sprite.SetMatrix(pixel.IM.Moved(win.Bounds().Center()))
	sprite.Draw(win)

	for !win.Closed() {
		win.Update()
	}
}

func main() {
	pixelgl.Run(run)
}
```

Now, let's take a deep look at this line.

```go
	sprite.SetMatrix(pixel.IM.Moved(win.Bounds().Center()))
```

We already know what it does, but let's break it down once again.

```go
pixel.IM
```

As we've already discovered, `pixel.IM` is the identity matrix. It does nothing, no transformations. When we construct a matrix, we always start off from here, the identity matrix. Then we construct our desired matrix using successive applications of the matrix methods.

```go
win.Bounds().Center()
```

As you could guess, `win.Bounds()` returns a rectangle, the bounds of the window. Getting it's center is no surprise.

```go
pixel.IM.Moved(win.Bounds().Center())
```

Here's the first interestinig matrix method, [Moved](https://godoc.org/github.com/faiface/pixel#Matrix.Moved). It only takes one parameter, a delta vector. The matrix will be moved (translated) by this vector.

## Rotation

Now, let's take a look at another useful matrix method, [Rotated](https://godoc.org/github.com/faiface/pixel#Matrix.Rotated). It takes two arguments. The first argument is a vector that we'll be rotating everything around. The second argument is an angle in radians. Simple, right?

First, let's split our matrix line into a few lines for clarity. Change this

```go
	sprite.SetMatrix(pixel.IM.Moved(win.Bounds().Center()))
```

to this

```go
	mat := pixel.IM
	mat = mat.Moved(win.Bounds().Center())
	sprite.SetMatrix(mat)
```

Now, let's go ahead and add a rotation.

```go
	mat := pixel.IM
	mat = mat.Moved(win.Bounds().Center())
	mat = mat.Rotated(win.Bounds().Center(), math.Pi/4)
	sprite.SetMatrix(mat)
	sprite.Draw(win)
```

So, we first moved the sprite to the center of the window, then we rotated it around the center of the window by 45 degrees. Run the code and see for yourself!

[[images/03_moving_scaling_and_rotating_with_matrix_rotate.png]]

Ugh, what's those pixely artifacts? The picture is no longer as smooth as it was before. That's no good. To fix this, we need to tell the window, that we want our pictures be drawn smoothly and not pixely, this is no pixel art. To do that, add this line.

```go
	win, err := pixelgl.NewWindow(cfg)
	if err != nil {
		panic(err)
	}

	win.SetSmooth(true)
```

When we run the program now, our picture is perfectly smooth, crisp, beautiful!

[[images/03_moving_scaling_and_rotating_with_matrix_smooth.png]]

## Scaling

Scaling is very similar to rotating. There are two methods for scaling, [Scaled](https://godoc.org/github.com/faiface/pixel#Matrix.Scaled) and [ScaledXY](https://godoc.org/github.com/faiface/pixel#Matrix.ScaledXY). The first one scales everything around a certain position by a `float64` scalar. The second one scales independently in each axis.

Let's add some crazy scaling!

```go
	mat := pixel.IM
	mat = mat.Moved(win.Bounds().Center())
	mat = mat.Rotated(win.Bounds().Center(), math.Pi/4)
	mat = mat.ScaledXY(win.Bounds().Center(), pixel.V(0.5, 2))
	sprite.SetMatrix(mat)
	sprite.Draw(win)
```

[[images/03_moving_scaling_and_rotating_with_matrix_scaled_xy.png]]

Well, that looks weird. Let's swap the rotation and scaling.

```go
	mat := pixel.IM
	mat = mat.Moved(win.Bounds().Center())
	mat = mat.ScaledXY(win.Bounds().Center(), pixel.V(0.5, 2))
	mat = mat.Rotated(win.Bounds().Center(), math.Pi/4)
	sprite.SetMatrix(mat)
	sprite.Draw(win)
```

[[images/03_moving_scaling_and_rotating_with_matrix_scale_then_rotate.png]]

Notice the difference. The order of transformations matters a lot.

In fact, if we didn't call `Moved` before anything else, we could simplify our code. Remember, without `Moved` the sprite is located at the position (0, 0). So, if we scale and rotate the sprite around (0, 0) and only then move it, we get the same result.

```go
	mat := pixel.IM
	mat = mat.ScaledXY(pixel.V(0, 0), pixel.V(0.5, 2))
	mat = mat.Rotated(pixel.V(0, 0), math.Pi/4)
	mat = mat.Moved(win.Bounds().Center())
	sprite.SetMatrix(mat)
	sprite.Draw(win)
```

We can simplify this code even further. Remember that the (0, 0) vector can be represented as a simple `0`?

```go
	mat := pixel.IM
	mat = mat.ScaledXY(0, pixel.V(0.5, 2))
	mat = mat.Rotated(0, math.Pi/4)
	mat = mat.Moved(win.Bounds().Center())
	sprite.SetMatrix(mat)
	sprite.Draw(win)
```

Nice, isn't it? Representing the (0, 0) vector this way is both nice and idiomatic.

## Dynamic

I think we've got a pretty good understanding of what matrix does. But our screen is still quite static. That sucks! Let's get thing moving!

But first, that background is getting a bit old. Let's change it!

```go
	win.Clear(colornames.Firebrick)
```

Up until now, we've done all of our drawing before the main loop. If we want to make things on the screen move, we can't draw them just once. We need to draw them over and over again, every time in a different position. We need to draw them inside the main loop. Let's do that!

```go
	sprite := pixel.NewSprite(pic, pic.Bounds())

	win.Clear(colornames.Firebrick)

	for !win.Closed() {
		mat := pixel.IM
		mat = mat.ScaledXY(0, pixel.V(0.5, 2))
		mat = mat.Rotated(0, math.Pi/4)
		mat = mat.Moved(win.Bounds().Center())
		sprite.SetMatrix(mat)
		sprite.Draw(win)

		win.Update()
	}
```

Also, let's remove that scaling, why won't need it right now.

```go
	sprite := pixel.NewSprite(pic, pic.Bounds())

	win.Clear(colornames.Firebrick)

	for !win.Closed() {
		mat := pixel.IM
		mat = mat.Rotated(0, math.Pi/4)
		mat = mat.Moved(win.Bounds().Center())
		sprite.SetMatrix(mat)
		sprite.Draw(win)

		win.Update()
	}
```

Now, we're going to make our gopher rotate round the clock. To accomplish that, in each frame, our sprite has to be rotated a little more than it was in the previous frame. For that, we'll introduce a new variable called `angle`, that will carry the angle of rotation.

```go
	angle := 0.0

	for !win.Closed() {
		angle += 0.05

		mat := pixel.IM
		mat = mat.Rotated(0, angle)
		mat = mat.Moved(win.Bounds().Center())
		sprite.SetMatrix(mat)
		sprite.Draw(win)

		win.Update()
	}
```

At the beginning, the angle will be 0, no rotation. In each frame, we increase the angle by 0.05 radians and draw the rotated sprite, easy. Let's run the code!

[[images/03_moving_scaling_and_rotating_with_matrix_no_clear.png]]

Oh, that's surprisingly beautiful! Not what we wanted though. The problem is, that we successively draw the sprite, but only clear the window once, before the main loop. We need to clear it before every frame this time.

```go
	sprite := pixel.NewSprite(pic, pic.Bounds())

	angle := 0.0

	for !win.Closed() {
		angle += 0.05

		win.Clear(colornames.Firebrick)

		mat := pixel.IM
		mat = mat.Rotated(0, angle)
		mat = mat.Moved(win.Bounds().Center())
		sprite.SetMatrix(mat)
		sprite.Draw(win)

		win.Update()
	}
```

Now everything works as expected.

[[images/03_moving_scaling_and_rotating_with_matrix_clear.png]]

## Improvements

There's one little technical problem with our rotation. The observable speed of the rotation might not be consistent. Why is that? In each frame, we increment the angle by 0.05. This would be fine if each frame took the exact same amount of time. However, that might not be true. For example, try disabling VSync. It becomes really inconsistent.

How to fix that? If we knew how long a particular frame took, we could adjust our rotation speed to that time. That time is a video game development concept called "delta time" or dt. Calculating it in Go is very easy, just add these lines.

```go
	last := time.Now()
	for !win.Closed() {
		dt := time.Since(last).Seconds()
		last = time.Now()

		angle += 0.05

		win.Clear(colornames.Firebrick)
```

We introduce a new variable called `last`. It contains the time of the start of the previous frame. When we at the beginning of a new frame subtract the current time and the `last` time, we actually get time that the previous frame took. Now, we can use this time to adjust the speed of the rotation.

```go
	last := time.Now()
	for !win.Closed() {
		dt := time.Since(last).Seconds()
		last = time.Now()

		angle += 3 * dt
```

Now, the speed of the rotation is consistent, no matter how long the frames take.

Here's the whole code of the program we created in this part.

```go
package main

import (
	"image"
	"os"
	"time"

	_ "image/png"

	"github.com/faiface/pixel"
	"github.com/faiface/pixel/pixelgl"
	"golang.org/x/image/colornames"
)

func loadPicture(path string) (pixel.Picture, error) {
	file, err := os.Open(path)
	if err != nil {
		return nil, err
	}
	defer file.Close()
	img, _, err := image.Decode(file)
	if err != nil {
		return nil, err
	}
	return pixel.PictureDataFromImage(img), nil
}

func run() {
	cfg := pixelgl.WindowConfig{
		Title:  "Pixel Rocks!",
		Bounds: pixel.R(0, 0, 1024, 768),
		VSync:  true,
	}
	win, err := pixelgl.NewWindow(cfg)
	if err != nil {
		panic(err)
	}

	win.SetSmooth(true)

	pic, err := loadPicture("hiking.png")
	if err != nil {
		panic(err)
	}

	sprite := pixel.NewSprite(pic, pic.Bounds())

	angle := 0.0

	last := time.Now()
	for !win.Closed() {
		dt := time.Since(last).Seconds()
		last = time.Now()

		angle += 3 * dt

		win.Clear(colornames.Firebrick)

		mat := pixel.IM
		mat = mat.Rotated(0, angle)
		mat = mat.Moved(win.Bounds().Center())
		sprite.SetMatrix(mat)
		sprite.Draw(win)

		win.Update()
	}
}

func main() {
	pixelgl.Run(run)
}
```