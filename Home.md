<p align="center">
<img src="https://raw.github.com/jdourlens/RasMoon/master/img/rasmoon_logo.png">
</p>

RasMoon has a special part for for [Love2D games](https://love2d.org/) called [RasLove](https://github.com/jdourlens/RasMoon/wiki/RasLove).

> RasMoon is licensed under the liberal [zlib/libpng license](http://opensource.org/licenses/zlib-license.php). That means you can use it freely for any purpose including commercial ones.

# Installation

Just clone the repository and require the <code>index.lua</code>.

# Documentation

## Core

RasMoon's core is amazing for <b>BIG/PROCEDURE</b> program architecture. The available keywords/functions are most of the time the same as Lua but with a different syntax. The first letter is capital and the parameters a put inside a anonymous table (see sample). You should mix RasMoon Core for main routine of your application then pure lua for little tasks.

* <code>Expression {}</code> Create a new expression from a string, function or group of expression
* <code>Condition {}</code> Create a new Condition from a string or function
* <code>Do {}</code> Execute an expression.
* <code>If {}</code> {condition, do:Expression, Else:Expression}
* <code>While {}</code> {condition, do:Expression}
* <code>For {}</code> {table, do:Expression(key, value)}
* <code>Type {}</code> Same as builtin <code>type()</code> but with Expression and Condition support Type{}.
* <code>Print {}</code> Same as bultin <code>print()</code> but enhanced with table.
* <code>Group {}</code> returns an expression from  multiple expressions.
```lua
X = -2

printX = function() print(X) end

Condition { 'Negative', 'X < 0' } -- {name of condition, code}
Expression { 'increment', 'X++' } -- {name of expression, code or function or Group{}}
Expression { 'false' , 'print("X is not positive")' }
Expression { 'printAndIncrement', Group {'print("New iteration")', printX, 'increment' } }


If { 'Negative' , 'false' } --Could be Do{'false'}
While { 'Negative' , 'printAndIncrement' }
If { 'Negative' , false, 'print("X is positive")' } --If {Cond, then else}

--[[ output:
X is not positive
New iteration
-2
New iteration
-1
X is positive
]]--
```

## Code fast

* Because writting <code>if object ~= nil then</code> must be simpler, RasMoon let's you write <code>if _(object) then</code>.

### Only in RasMoon evaluated code:
* Use C's increment <code>++</code>, <code>--</code>. eg: <code>Value++</code> will be executed as <code>Value = Value + 1</code>
* Use C's increment assignation like <code>+=</code>, <code>-=</code>, <code>*=</code>, <code>/=</code>. eg: <code>Value += 1</code> will be executed as <code>Value = Value + 1</code>

## String extension

RasMoon extend the standard Lua String librairy with the following function:
* <code>string.split(string, delim)</code> Split a string in a table of delimitted elements.
* <code>string.join(string, delim = "")</code> Put a table of string as a string, including or not delim around each element
* <code>string.starts(string, starting)</code> Check if string starts with 'starting'
* <code>string.ends(string, ending)</code> Check if string ends with 'ending'
* <code>string.explode(string)</code> Explode the string in a table of char
* <code>string.stripchar(string, char)</code> remove chr character from a string.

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

Here is some sample code for the priority queue. You should note that all other datastructure have the same usage (without the sort function).

```lua
sorter = function(a, b) return a < b end
q = New.PriorityQueue(sorter) --Queue Creation
q:push(1)
q:push(9, 4)             --Pushing multiple values
print("Size:", q:size())
print("Pop1:", q:pop()) --use get() to avoid queue modification
print("Size:", q:size())
print("Pop2:", q:pop())
print("Pop3:", q:pop())
print("Pop4:", q:pop())
--[[ output:
Size:	3
Pop1:	9
Size:	2
Pop2:	4
Pop3:	1
Pop4:	nil
]]--
```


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

* <code>New.File(filename)</code> returns a table containing a file content line by line
usage:
```lua
myFile = New.File("test.txt")
for line, content in ipairs(myFile) do
   print(line, content)
end
```

## Functions

* <code>Function.Memoize(function, hard = false)</code> returns the [Memoized function](http://en.wikipedia.org/wiki/Memoization). If hard is set to true. The garbage collector won't mind of the memoized function (kind of dangerous for memory usage).

```lua
function test(s)
   print("working")
   return (s .. "funny!")
end

mtest = Function.Memoize(test)
print(mtest("this is "))
print(mtest("this is "))
print(mtest("this is not "))
print(mtest("this is "))
print(mtest("this is not "))
--[[output:
working
this is funny!
this is funny!
working
this is not funny!
this is funny!
this is not funny!
]]--
```

* <code>Function.Curry(function, ... (params))</code> returns the [Curryied function](http://en.wikipedia.org/wiki/Currying). 

```lua
function test2(name, x, y)
   print("my name is " .. name .." and i'm at " .. x .. "/" .. y ..".")
end

ctest = Function.Curry(test2, 10, 12)
ctest("Bob")

--[[outputs:
my name is Bob and i'm at 10/12.
--]]
```