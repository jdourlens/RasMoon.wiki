Welcome to the RasMoon wiki!

<p align="center">
<img src="https://raw.github.com/jdourlens/RasMoon/master/img/rasmoon_logo.png">
</p>

here you'll see the what RasMoon is made of!

> RasMoon is licensed under the liberal [zlib/libpng license](http://opensource.org/licenses/zlib-license.php). That means you can use it freely for any purpose including commercial ones.

# Documentation

## String extension

RasMoon extend the standard Lua String librairy with the following function:
* <code>string.split(string, delim)</code> Split a string in a table of delimitted elements.
* <code>string.join(string, delim = "")</code> Put a table of string as a string, including or not delim around each element
* <code>string.starts(string, starting)</code> Check if string starts with 'starting'
* <code>string.ends(string, ending)</code> Check if string ends with 'ending'
* <code>string.explode(string)</code> Explode the string in a table of char

## Data and objects

### Data namespace

* <code>Data.copy(table)</code> aka <code>table.copy(table)</code> Returns a copy of a table!
* <code>Data.save(table, filename)</code> Save a table and all it's content to a file
* <code>Data.restore(filename)</code> aka <code>table.restore(filename)</code> Returns the table saved in a file.

### New Objects

#### Data structures

Here are the standard <a href="http://en.wikipedia.org/wiki/FIFO_(computing)">FIFO</a>, <a href="http://en.wikipedia.org/wiki/LIFO_(computing)">LIFO</a> and all you want datastructure implementation. The member functions are <code>push()</code>, <code>get()</code>, <code>pop()</code>, <code>size()</code>.

* <code>New.Queue()</code>
* <code>New.Stack()</code>
* <code>New.PriorityQueue(sorter)</code> The sorter parameter is the same as in builtin <code>table.sort()</code>.

#### Not important but usefull

* <code>New.UID()</code> provide an easy way to have uid.
usage:
```lua
     provider = New.UID();
     uid = provider:get();
```

* <code>New.Observer(table, callback)</code> returns a table observer, aka <code>table.observer()</code>
usage:
```lua
local myCallback = function(old, new)
                      print("this is the callback!")
                      if old ~= nil then print("this is the old val " .. old) end
                      if new ~= nil then print("this is the new val " .. new) end
                   end
myTable = {}
myTable = New.Observer(myTable, myCallback)
myTable[8] = 2
myTable[8] = 5
a = myTable[8]

--[[ output:
this is the callback!
this is the new val 2
this is the callback!
this is the old val 2
this is the new val 5
this is the callback!
this is the old val 5
]]--
```
