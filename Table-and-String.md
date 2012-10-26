These are the implementation of the [Split](http://en.wikipedia.org/wiki/String_manipulation_algorithm#split) / [Join](http://en.wikipedia.org/wiki/String_manipulation_algorithm#join) functions. 
They are really handy when you must deal with csv files.
## To.String

This function cut a string into substring separated by delimiter

    RasMoon.String.To.Table(string, delimiter)

## From.String

Concatenate all string of a tab to a new string and add the delim in between.

    string = RasMoon.Table.To.String(tab, delim)

# Sample usage


    tab = RasMoon.Table.From.String("Hello, my name is Bob.", " ")
    
    print("table:")
    for i,v in ipairs(tab) do
       print(i,v)
    end
    
    print("to string:", RasMoon.Table.To.String(tab, " "))

Will output:

    table:
    1	Hello,
    2	my
    3	name
    4	is
    5	Bob.
    to string:	Hello, my name is Bob.
