# app data
a fancy way of saving variables between FOS reloads (per app)

you can access it with `app.data`
its a table, you can save most of variable types

To add things just add variable like to normal table
after you are done with adding stuff do `app.data:save()` (remember use `:` not `.`)

# example
```lua
-- save color
app.data.color = vec(1, 0.59, 0.8)
app.data.save()
```