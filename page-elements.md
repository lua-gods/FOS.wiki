## Page elements? what are those?

Page elements are just table with special info to tell how to draw it

# Creating element
1. create a table `{}`
2. put components

## Components:

# type (string) (required)
There are 3 types: text, texture, rectangle

# pos (vector2)
controls position of element
0, 0 is top left corner of screen

`pos = vec(0, 0)`

# size (number, rectangle uses vec2)
controls size of element

`size = 1`,
`size = vec(16, 16)`

# wrap_after (number) (works only with text)
after how many pixels text should go to text line

`wrap_after = 96`

# text (string) (works only with text type)
text that will be displayed

`text = "Hello World"`

# texture (texture) (works only with texture type)
texture that will be rendered

`texture = <texture>`


color, select_color