In this part, we're going to learn how to draw text using various fonts and how to get text input from the user.

## font.Face

In order to draw any text, a font is required. You might have already noticed, that Pixel tries to be very compatible with standard Go packages, such as `"image"`, `"image/color"`, `"time"`, and so on. Unfortunately, there's no font package in the Go standard library.

However, there's a semi-standard package called [`"golang.org/x/image/font"`](https://godoc.org/golang.org/x/image/font). I must say, this package deserves to be considered standard, it's remarkably well designed and easy to use. It defines one important interface: [font.Face](https://godoc.org/golang.org/x/image/font#Face). Anything implementing this interface is a font object. There are many implementations of this interface found, for example, in [`"golang.org/x/image/font/basicfont"`](https://godoc.org/golang.org/x/image/font/basicfont), [`"golang.org/x/image/font/inconsolata"`](https://godoc.org/golang.org/x/image/font/inconsolata) and [`"github.com/golang/freetype/truetype"`](https://godoc.org/github.com/golang/freetype/truetype).

As you can see, Go community has already done a great deal of work regarding fonts. Pixel makes use of this work, thus supporting large variety of fonts out of the box. Let's see how we do it!