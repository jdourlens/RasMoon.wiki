The <a href="http://en.wikipedia.org/wiki/Queue_(abstract_data_type)">queue</a> is a really usefull data type. It is also know as **F**irst **I**n **F**irst **O**ut and is the opposite of the <a href="https://github.com/jdourlens/RasMoon/wiki/Stack">stack</a>.

> It can be used with <a href="https://github.com/jdourlens/RasMoon/wiki/Observers">observers</a>.

Members are:
* push : add element(s)
* pop : get element
* size : get size

Here is some sample code:

    q = RasMoon.Data.Queue() --Queue Creation
    q:push(1)
    q:push(2, 3)             --Pushing multiple values
    print("Size:", q:size())
    print("Pop1:", q:pop())
    print("Size:", q:size())
    print("Pop2:", q:pop())
    print("Pop3:", q:pop())
    print("Pop4:", q:pop())

Output:

    Size:	3
    Pop1:	1
    Size:	2
    Pop2:	2
    Pop3:	3
    Pop4:	nil