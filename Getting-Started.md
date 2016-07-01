# Install

To get on your way to moonmint app, first install via Luarocks. To install moonmint's dependencies, a version of openSSL and CMake should be present on your system. If Luarocks cannot find your openSSL library during install, provide it with `OPENSSL_LIBDIR=path/to/openssl`. This may happen on OSX. 

A normal install (sudo as needed):
```sh
luarocks install moonmint
```

# First Application

A simple but complete moonmint application can be written in only a few lines of code.
A canonical "Hello, World!" example is very easy.

```lua
local moonmint = require 'moonmint'
local app = moonmint()

app:get('/', 'Hello, World!')

app:start()
```

Save the following Lua script to app.lua, and the run the script with `lua app.lua`. Open up a browser and go to `http://localhost:8080` to see your masterpiece.