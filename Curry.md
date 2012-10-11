Ever bored of typing the same parameters, just [curry](http://en.wikipedia.org/wiki/Currying) your function!

    function test2(name, x, y)
       print("my name is " .. name .." and i'm at " .. x .. "/" .. y ..".")
    end
    
    ctest = RasMoon.Function.Curry(test2, 10, 12)
    ctest("Bob")

Will output:

    my name is Bob and i'm at 10/12.
