# Page elements? what are those?

Page elements are just tables with special info to tell how to draw it

## Creating element
1. create a table `{}`
2. put components

# Components:

## type (string) (required)
There are 4 types: text, texture, rectangle, marker

text is used for drawing text

texture is used to draw texture

rectangle draws rectangle

marker is just invisible and only accepts pos and size

## pos (vector2)
controls position of element
0, 0 is top left corner of screen

`pos = vec(0, 0)`

## size (number, rectangle uses vec2)
controls size of element

`size = 1`,
`size = vec(16, 16)`

## wrap_after (number) (works only with text)
after how many pixels text should go to text line

`wrap_after = 96`

## text (string) (works only with text type)
text that will be displayed

`text = "Hello World"`

## texture (texture) (works only with texture type)
texture that will be rendered

`texture = <texture>`

## pressAction (function, boolean)
makes element selectable
if its function it will be called when its selected and pressed

`pressAction = true`,
`pressAction = function() APP.open() end`

## color, select_color (vec3, vec4, string)
color that will be used for rendering element
select_color will be used instead of color if element selected

vec3 is rgb from 0 to 1

vec4 is rgba from 0 to 1

string is color from theme `<theme, default or light or dark>.<color name>`
when `<theme>.` is not provided it will use current theme instead (default)

`color = vec(1, 0.7, 0.82)`,
`select_color = vec(0.7, 0.22, 1, 1)`,
`color = "dark.text"`,
`select_color = "text_select"`