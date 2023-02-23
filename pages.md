## How to create a page?

1. create table variable
```lua
app.pages.<page name> = {
    orientation = "portrait" -- if its set to "landscape", true, 1 screen will rotate
    resolution_multiplier = 1, -- multiplier for screen resolution
    -- elements here
}
```
2. replace `<page name>` with name of page, `main` will be used when opening app
3. add elements [page elements](https://github.com/lua-gods/FOS/wiki/page-elements)