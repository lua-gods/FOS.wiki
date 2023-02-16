# file system
app data but global?

you can access it with `fileSystem`
its a table, you can save most of variable types

To add things just add variable like to normal table
after you are done with adding stuff do `fileSystem.save()`

# example
```lua
if  not fileSystem.photos then
    fileSystem.photos = {}
end

fileSystem.photos["cat"] = image:save()

fileSystem.save()
```