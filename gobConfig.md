Config file read/write operations

`os.loadAPI("apis/gobConfig")`

## gobConfig.read(file)
Reads target config file (string) and returns table of contents.

`config = gobConfig.read("config/myconfig")`

## gobConfig.write(file, config)
Writes config to target file. Target file will be completely overwritten, so don't target anything other than the source config file (i.e. the file it was read from with `gobConfig.read()`).

`gobConfig.write("config/myconfig", config)`