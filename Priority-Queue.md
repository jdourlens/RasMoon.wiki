The <a href="http://en.wikipedia.org/wiki/Priority_queue">priority queue</a> is a really usefull data type. 

> It can be used with <a href="https://github.com/jdourlens/RasMoon/wiki/Observers">observers</a>.

Members are:
* push : add element(s)
* pop : get element
* size : get size

Here is some sample code:

    sorter = function(a, b) return a < b end
    q = RasMoon.Data.Queue(sorter) --Queue Creation
    q:push(1)
    q:push(9, 4)             --Pushing multiple values
    print("Size:", q:size())
    print("Pop1:", q:pop())
    print("Size:", q:size())
    print("Pop2:", q:pop())
    print("Pop3:", q:pop())
    print("Pop4:", q:pop())

Output:

    Size:	3
    Pop1:	9
    Size:	2
    Pop2:	4
    Pop3:	1
    Pop4:	nil

In case you don't provide a sorting function, the default is:

    default = function(a, b) return a > b end