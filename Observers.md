

> This is not the final version of Observers.

Observers is a way to watch data access! Create a table and call a callback each time a data is read/write.

    local myCallback = function(old, new)
                          print("this is the callback!")
                          if old ~= nil then print("this is the old val " .. old) end
                          if new ~= nil then print("this is the new val " .. new) end
                       end
    
    myTable = {"orange", "red"}
    myTable = observer(myTable, myCallback)
    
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

