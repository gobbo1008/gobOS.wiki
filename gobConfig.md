Config file read/write operations

`os.loadAPI("apis/gobConfig")`

## gobConfig.read(file)
Reads target config file (string) and returns table of contents.
If target file does not exist, an empty table gets returned (as if the file is empty) to be written later.

`config = gobConfig.read("config/myconfig")`

## gobConfig.write(file, config)
Writes config to target file. Target file will be completely overwritten, so don't target anything other than the source config file (i.e. the file it was read from with `gobConfig.read()`).

`gobConfig.write("config/myconfig", config)`