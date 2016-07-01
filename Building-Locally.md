To develop moonmint, clone the repository to your local machine, and use the `genLocalRockspec.lua` script to create a rockspec that you can install locally with Luarocks. Then use Luarocks to install the package locally, into what ever tree you like. 

### Generate the local rockspec:
```sh
lua genLocalRockspec.lua
```

The generator script simply writes a local rockspec that points to the local project. If there is a cleaner way
to do this (i.e, not need the generator script), please raise an issue :smile:

### Install or reinstall locally for testing:
```sh
luarocks make moonmint-local-0.rockspec
```

After running luarocks make to build moonmint locally, you can run your server normally. To hack on the moonmint core, just make the changes you need, and rerun `luarocks make`.