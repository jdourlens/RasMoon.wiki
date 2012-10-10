
Observers is a way to watch data access! Create a table and call a callback each time a data is read/write.

    local myCallback = function(old, new)
                          print("this is the callback!")
                          if old ~= nil then print("this is the old val " .. old) end
                          if new ~= nil then print("this is the new val " .. new) end
                       end
    
    myTable = {"orange", "red"}
    myTable = RasMoon.Observer(myTable, myCallback)
    
    myTable[8] = 2
    myTable[8] = 5
    a = myTable[8]


The output will look like

    this is the callback!
    this is the new val 2
    this is the callback!
    this is the old val 2
    this is the new val 5
    this is the callback!
    this is the old val 5





### Observers with RasMoon data structures

You can also use Observers with RasMoon.data.* (Queue, Stack PriorityQueue).

    local myCallback = function(old, new)
                          if type(new) == "number" then
                             print("this is the new val ", new)
                          end
                       end
    
    q = RasMoon.Data.Queue()
    
    q = RasMoon.Observer(q, myCallback)
     
    q:push(1,9,4)
    
    print("Size:", q:size())
    print("Pop1:", q:pop())
    print("Size:", q:size())
    print("Pop2:", q:pop())
    print("Pop3:", q:pop())
    print("Pop4:", q:pop())


The outpu will be:

    this is the new val 	1
    this is the new val 	9
    this is the new val 	4
    Size:	3
    Pop1:	1
    Size:	2
    Pop2:	9
    Pop3:	4
    Pop4:	nil


