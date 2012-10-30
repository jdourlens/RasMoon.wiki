Welcome to the RasMoon wiki!

<p align="center">
<img src="https://raw.github.com/jdourlens/RasMoon/master/img/rasmoon_logo.png">
</p>

here you'll see the what RasMoon is made of!

> RasMoon is licensed under the liberal [zlib/libpng license](http://opensource.org/licenses/zlib-license.php). That means you can use it freely for any purpose including commercial ones.

# Documentation

## String extension

RasMoon extend the standard Lua String librairy with the following function:
* string.split(string, delim) --Split a string in a table of delimitted elements.
* string.join(string, delim = "") --Put a table of string as a string, including or not delim around each element
* string.starts(string, starting) --Check if string starts with 'starting'
* string.ends(string, ending) --Check if string ends with 'ending'
* string.explode(string) --Explode the string in a table of char

## Data

* [Memoize : simple way to memoize a function](https://github.com/jdourlens/RasMoon/wiki/Memoize)
* [Curry : simple way for currying a function](https://github.com/jdourlens/RasMoon/wiki/Curry)