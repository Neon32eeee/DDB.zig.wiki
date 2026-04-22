## Data Storage
DDB uses snapshot storage, which means it initially stores everything in an in-memory format, but with the ability to save to disk.

### File Storage Structure
When `db.save()` is called, DDB first saves everything to the main file, which is specified using db.path. Also, all lengths are u32

1. Main File

Data is written to the main file in the following format:
```
[key length][key][tname length][tname][row len][scheme len][len field][field]
```
In this format, the key itself is used for subsequent restoration of db.tables and also for subsequent table file creation. The tname is then used for restoring each table.

2. Table File

All these files are stored in folders to prevent file conflicts. The folder name is db.path + "dir". The table file contains all the elements of the table in a more complex format:
```
[key length][key][type byte][value length (if type byte = 1)][value][end byte]
```
In this format, the key is the name of the element's field, and the type byte is read using the following map:

`0` - i32   
`1` - []const u8   
`2` - bool   
`3` - f64 (converts to u64 in file)   
`4` - i8   
`5` - i16   
`6` - i64   
`7` - u8   
`8` - u16   
`9` - u32   
`10` - u64   
`11` - array    

The value length is read and written only if the type is []const u8 (byte = 1). The end byte is used to determine whether this is the last element; if not, it is 1; otherwise, if the last element is 0.