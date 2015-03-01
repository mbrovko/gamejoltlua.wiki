# Home

Welcome. Take a look at navigation bar to.. well, navigate between the pages.

#Usage

Put the files from the repo into your app's folder.

```lua
local GJ = require "gamejolt"

GJ.init(gameID, gameKey)
GJ.authUser(username, usertoken)
GJ.openSession()

-- your further manipulations
```

If you're using [LÖVE](http://love2d.org), you can also pass an optional paratemeter to GJ.init that equals to table of arguments passed to your app through [love.load](https://love2d.org/wiki/love.load), so gamejolt.lua can handle [Quick Play](http://gamejolt.com/api/doc/game/users/).