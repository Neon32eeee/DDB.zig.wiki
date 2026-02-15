The **DB** type is provided as a function that returns an instance of itself (`@This()`), with the following fields:

- `path`          — stores the file path where the database will be saved
- `tables`        — hash map that contains all created tables (`std.AutoHashMap([]const u8, *Table)`)
- `allocator`     — memory allocator used by the database and all its tables/elements
- `metadata_buffer` — internal buffer used to ensure correct memory management during save/load

### Function breakdown (DB)

- **`init`**  
  Purpose: creates and initializes a new database instance  
  Signature:  
  ```zig
  init(name_file: []const u8, allocator: std.mem.Allocator) !@This()
  ```

- **`deinit`**  
  Purpose: frees all resources (tables, elements, buffers)  
  Signature:  
  ```zig
  deinit(db: *@This()) void
  ```

- **`createTable`**  
  Purpose: creates a new table with given name and element type, registers it in `db.tables`  
  Signature:  
  ```zig
  createTable(db: *@This(), name: []const u8, comptime T: type) !void
  ```

- **`getTable`**  
  Purpose: returns pointer to existing table or `null`  
  Signature:  
  ```zig
  getTable(db: @This(), name: []const u8) ?*Table
  ```

- **`save`** / **`load`**  
  Save entire database (all tables + all elements) to file  
  Load and reconstruct the whole structure from file

### Examples

#### 1. Creating DB + table through DB

```zig
const std = @import("std");
const ddb = @import("ddb"); // your library

pub fn main() !void {
    var gpa = std.heap.GeneralPurposeAllocator(.{}){};
    defer _ = gpa.deinit();
    const allocator = gpa.allocator();

    var db = try ddb.DB().init("mydata.db", allocator);
    defer db.deinit();

    const User = struct {
        id:   i32,
        name: []const u8,
        age:  u16,
    };

    // create table via DB (recommended way)
    try db.createTable("users", User);

    // get pointer to the table we just created
    const users_table = db.getTable("users").?;
}
```

#### 2. Adding rows, getting by index, iterating

```zig
// continuing from previous code...

const users_table = db.getTable("users").?;

// adding rows
try users_table.append( Types.Element.fromStruct(User, .{ .id = 1, .name = "Alice", .age = 25 }) );
try users_table.append( Types.Element.fromStruct(User, .{ .id = 2, .name = "Bob",   .age = 34 }) );
try users_table.append( Types.Element.fromStruct(User, .{ .id = 3, .name = "Carol", .age = 19 }) );

// get row by index
if (users_table.get(1)) |row| {
    const user = try row.toStruct(User);
    std.debug.print("User #2: {s}, age {d}\n", .{ user.name, user.age });
    // → User #2: Bob, age 34
}

// iteration (recommended way)
var iter = users_table.iterator();
while (iter.next()) |elem| {
    const u = try elem.toStruct(User);
    std.debug.print("→ {d} | {s} | {d}\n", .{ u.id, u.name, u.age });
}

// or classic for-loop style
for (users_table.rows.items, 0..) |elem, i| {
    const u = try elem.toStruct(User);
    std.debug.print("[{d}] {s} ({d} y.o)\n", .{ i, u.name, u.age });
}
```

#### 3. Save & Load full example

```zig
// save everything
try db.save();

// ... later, in another run or after restart

var db2 = try ddb.DB().init("mydata.db", allocator);
defer db2.deinit();

try db2.load();  // restores all tables and all rows

const users = db2.getTable("users").?;
std.debug.print("Loaded table '{s}' with {d} rows\n", .{
    users.tname,
    users.rows.items.len
});
```