In this part, we'll learn how draw pictures on the screen using sprites.

## What's sprite?

[Sprite](https://en.wikipedia.org/wiki/Sprite_(computer_graphics)) is an ancient concept in video game development. In the old times, a sprite was usually a 16x16px or 32x32px "stamp" that could be stamped on the screen. One sprite could be the picture of the player, more sprites could be used to display enemies and platforms, and so on. This allowed efficient drawing of complicated scenes. Here's a screenshot of an old C64 game shamelessly taken from [Wikipedia](https://en.wikipedia.org/wiki/Main_Page).

[[https://upload.wikimedia.org/wikipedia/commons/4/44/Sprites_in_a_C64_Game_%28named_Spittis_Search%29.jpg]]

Today, sprites still follow the same concept, however, allow for much wider range of possibilities. A sprite is basically a picture, which can be drawn somewhere on the screen. In Pixel, as we'll learn later, sprites (alongside all other graphical objects) can be drawn not only on the screen, but onto an arbitrary [Target](https://godoc.org/github.com/faiface/pixel#Target).