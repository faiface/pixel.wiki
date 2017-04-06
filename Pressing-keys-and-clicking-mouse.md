In this part, we'll learn how to handle keyboard and mouse input from the player and utilize it to plant trees and move camera to look around the forest.

## Starting off

So far, we've learned how to create windows, load pictures and draw sprites, even move them. But we didn't have any control over them, except for through the code. That's about to change right now. Let's start with this code, you should be able to understand every single line of it, by now.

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

	win.SetSmooth(true)

	for !win.Closed() {
		win.Clear(colornames.Whitesmoke)
		win.Update()
	}
}

func main() {
	pixelgl.Run(run)
}
```

## Spritesheet

Today, we'll be planting trees, but we'll get clever about it. Instead of having a separate PNG file for each tree, we're going to use this spritesheet.

[[images/trees.png]]

As you can see, a spritesheet is a single image file that contains multiple other images in it. In our case, the spritesheet looks really tiny, because it's pixel art. Don't worry, we'll scale them up so they look a lot better.

Download the spritesheet to the directory of your program and let's go! First, we need to load the spritesheet.

```go
	win, err := pixelgl.NewWindow(cfg)
	if err != nil {
		panic(err)
	}

	win.SetSmooth(true)

	trees, err := loadPicture("trees.png")
	if err != nil {
		panic(err)
	}
```

Now, let's just go ahead and draw one of the trees in the spritesheet. How do we do that? Remember, [sprite constructor](https://godoc.org/github.com/faiface/pixel#NewSprite) takes two arguments: the actual picture and a rectangle, which specifies, which portion (frame) from the picture we want to draw. So, it's fairly easy, since we know that each tree in the spritesheet is 32x32 pixels large.

Here, we create a sprite that draws the lower-left tree from the spritesheet and draw it to the center of the screen.

```go
	treesSpritesheet, err := loadPicture("trees.png")
	if err != nil {
		panic(err)
	}

	tree := pixel.NewSprite(treesSpritesheet, pixel.R(0, 0, 32, 32))
	tree.SetMatrix(pixel.IM.Moved(win.Bounds().Center()))

	for !win.Closed() {
		win.Clear(colornames.Whitesmoke)

		tree.Draw(win)

		win.Update()
	}
```

Let's run the code!

[[images/04_pressing_keys_and_clicking_mouse_tiny.png]]

Oh sure, the tree it very tiny because we didn't scale it up. Let's fix that right away!

```go
	tree := pixel.NewSprite(treesSpritesheet, pixel.R(0, 0, 32, 32))
	tree.SetMatrix(pixel.IM.Scaled(0, 16).Moved(win.Bounds().Center()))
```

[[images/04_pressing_keys_and_clicking_mouse_blurry.png]]

That's better, but it's not good either. The tree is really blurry. That's because we've told the window to draw pictures smoothly. When they get scaled up, they end up looking like this. When doing pixel art, this is far from appropriate. We need to disable it.

Just delete this line.

```go
	win.SetSmooth(true) // delete this
```

Let's run the code now!

[[images/04_pressing_keys_and_clicking_mouse_pixely.png]]

Much better!