
moonmint provides an abstraction around the libuv filesystem that is non blocking. It is based
on Tim Caswell's [coro-fs](https://github.com/luvit/lit/blob/master/deps/coro-fs.lua), although it has been modified to work synchronously outside of the
libuv event loop and coroutines when necesarry. Essentially, you can always use simple syntax to read and write
to the filesystem, but get awesome asynchronous behavior when you need it.

```lua
local moonmint = require 'moonmint'
local app = moonmint()
local fs = moonmint.fs

-- Outside of libuv event loop - synchronous
local indexHtml = fs.sync.readFile('myIndex.html')

app:get('/', function (req, res)
	res:send(indexHtml)
end)

app:get('/dynamic', function (req, res)
	-- Inside uv event loop - asynchronous
	local data, err = fs.readFile('myChangingPage.html')
	res:send(data)
end)

app:start()
```
The moonmint fs module supports the same operations as coro-fs. The operations
are for the most part asynchronous wrappers around the libuv functions, with
a few goodies thrown in link `fs.rmrf` and `fs.mkdirp`.

* `fs.mkdir`
* `fs.open`
* `fs.unlink`
* `fs.stat`
* `fs.lstat`
* `fs.fstat`
* `fs.chmod`
* `fs.fchmod`
* `fs.read`
* `fs.write`
* `fs.close`
* `fs.symlink`
* `fs.readlink`
* `fs.access`
* `fs.rmdir`
* `fs.rmrf`
* `fs.scandir`
* `fs.readFile`
* `fs.writeFile`
* `fs.mkdirp`
* `fs.chroot`
