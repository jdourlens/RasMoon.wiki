Don't you think [Memoization](http://en.wikipedia.org/wiki/Memoization) is awesome in some cases? RasMoon provide a fast way to memoize a function. 

    func = RasMoon.Function.Memoize(func, hard)

Func is the func is the function to memoize. Hard is default to false, when it is set to true: every result will allways be stored and never garbage collected. 

> This only work for 1 parameter functions.

Here is a sample case:

    function test(s)
       print("working")
       return (s .. "funny!")
    end

    mtest = RasMoon.Function.Memoize(test)
    print(mtest("this is "))
    print(mtest("this is "))
    print(mtest("this is not "))
    print(mtest("this is "))
    print(mtest("this is not "))

Will output:

    working
    this is funny!
    this is funny!
    working
    this is not funny!
    this is funny!
    this is not funny!
 