# Other useful things

## `app.can_be_opened = true`
variable that when its false it will hide app from home screen

## `app.isPressed(key_name)`
returns true if key is pressed, false when not pressed, nil when key doesnt exist

## `app.setPage(page_name)`
sets current page to page with given name

## `app.redraw({...}, dont_update)`
redraws whole screen

if table is provided it will only redraw elements that their indexes are in that table

dont_update is boolean, if its true screen will not update