_Data.Iterate_ provide a fast and simple way to iterate your datastructure, copying it or not.

Sample code:

    q = RasMoon.Data.Queue()                                                         
    q:push(1,9,4)
    RasMoon.Data.IterateCopy(q, function(obj, size) print(obj, size) end)
    print("Size = ", q:size()) --it did not change                                                   
    RasMoon.Data.Iterate(q, function(obj, size) print(obj, size) end)
    print("Size = ", q:size()) --nah copy was done  

Will output:

    1	2
    9	1
    4	0
    Size = 	3
    1	2
    9	1
    4	0
    Size = 	0
