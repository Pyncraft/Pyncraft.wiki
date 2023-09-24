
## Windows
### Cmd
Make sure python is installed, then run
`pip3 install -r requirements.txt`
After that, run
`cd tools && env && cd .. && build`
Then, run `tools/build` and copy src/textures to dist/textures, and same for conf.ini.
The reason you have to do this is because cmd does not work with the batch copy commands, for some reason.

### Powershell
Make sure python is installed, then run
`pip3 install -r requirements.txt`
Then, run `tools/build` and copy src/textures to dist/textures, and same for conf.ini.
The reason you have to do this is because powershell does not work with the batch copy commands, for some reason.