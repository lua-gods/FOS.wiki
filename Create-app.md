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