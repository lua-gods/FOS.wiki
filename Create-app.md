### How to create app?

1. go to \<figura folder>/avatars/\<avatar folder>/FOS/apps/user/
2. create new text file
3. rename it to \<your app name>.lua and open it
4. add:
```lua
local app = APP.begin("APP ID", "DISPLAY NAME")
```
5. replace `"APP ID"` with app id (e.g. `"my_awesome_app"`) and `"DISPLAY NAME"` with name that will be displayed (e.g. `"my awesome app"`)
6. and now you should be able to see your app in home screen

Check out [pages](https://github.com/lua-gods/FOS/wiki/pages) if you want to know how to make page 

### here is example app that shows Hello World when opened
```lua
local app = APP.begin("my_awesome_app", "my awesome app")

app.pages.main = {
    {type = "text", text = "Hello World"}
}
```

### How to export app?

1. add:
```lua
return [=[
```
to the start of script

2. add:
```lua
]=]
```
to the end of script

3. now export option should be enabled in settings, go to settings app

4. go to apps category, your app name, and select export

5. it should export into \<figura folder>/config/FOS.exported_app.json