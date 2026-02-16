The **Element** type is provided as a struct that represents a single row/record in the table, with the following fields:
- `tname` — name of the table this element belongs to (used for type checking)
- `field` — hash map that contains all fields of this row (`std.StringHashMap(FieldType)`)

### Function breakdown (Element)

- **`get`**
  Purpose: returns the raw value of a field
  Signature:
  ```zig
  get(self: @This(), key: []const u8) ?FieldType
  ```

- **`getAs`**
  Purpose: returns field value cast to desired type
  Signature:
  ```zig
  getAs(self: @This(), comptime T: type, key: []const u8) ?T
  ```

- **`getInt`**
  Purpose: returns integer field value
  Signature:
  ```zig
  getInt(self: @This(), key: []const u8) ?i32
  ```

- **`getStr`**
  Purpose: returns string field value
  Signature:
  ```zig
  getStr(self: @This(), key: []const u8) ?[]const u8
  ```

- **`getBool`**
  Purpose: returns boolean field value
  Signature:
  ```zig
  getBool(self: @This(), key: []const u8) ?bool
  ```

- **`setAs`**
  Purpose: sets field value with type conversion
  Signature:
  ```zig
  setAs(self: *@This(), comptime T: type, key: []const u8, value: T) !void
  ```

- **`setInt`**
  Purpose: sets integer field value
  Signature:
  ```zig
  setInt(self: *@This(), key: []const u8, value: i32) !void
  ```

- **`setStr`**
  Purpose: sets string field value
  Signature:
  ```zig
  setStr(self: *@This(), key: []const u8, value: []const u8) !void
  ```

- **`setBool`**
  Purpose: sets boolean field value
  Signature:
  ```zig
  setBool(self: *@This(), key: []const u8, value: bool) !void
  ```

- **`save`** / **`load`**
  Save all fields to binary writer
  Load fields from binary reader

- **`deinit`**
  Purpose: frees hash map memory
  Signature:
  ```zig
  deinit(self: *@This()) void
  ```

### Examples

#### 1. Creating and filling Element manually

```zig
var elem = Types.Element{
    .tname = "users",
    .field = std.StringHashMap(Types.FiledType).init(allocator),
};
defer elem.deinit();

try elem.setInt("id", 1);
try elem.setStr("name", "Alice");
try elem.setBool("active", true);

try users_table.append(elem);
```

#### 2. Reading values from Element

```zig
// continuing from previous code...

if (users_table.get(0)) |row| {
    const id     = row.getInt("id")     orelse 0;
    const name   = row.getStr("name")   orelse "unknown";
    const active = row.getBool("active") orelse false;

    std.debug.print("{s} (id {d}, active: {})\n", .{name, id, active});
}
```