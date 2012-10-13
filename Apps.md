> This is the RasMoon.App complete sample. As it's still experimental the documentation is only here as a sample code.

Here is a complete sample:


    bob = {
       Name = "Bob",
       Enter = function(bundle)
                  print("Bob just arrived and i'm " .. bundle)
               end,
       Update = function()
                   while (true) do
                      print("Bob is working")
                      RasMoon.App.Sleep()
                   end
                end,
       Exit = function(bundle)
                  print("Bob just left because he said : " .. bundle)
               end
    }
    
    
    jack = {
       Name = "Jack",
       Enter = function()
                  print("Jack just arrived")
               end,
       Update = function()
                   local i = 0
                   while (i < 3) do
                      print("Jack is working")
                      i = i + 1
                      RasMoon.App.Sleep()
                   end
                   RasMoon.App.End("Bob", "You did a mistake!")
                end,
       Exit = function()
                  print("Jack just Left")
              end
    }
    
    
    RasMoon.App.New(jack)
    RasMoon.App.New(bob)
    
    RasMoon.App.Start("Bob", "happy")
    RasMoon.App.Start("Jack")


Will output:

    Bob just arrived and i'm happy
    Jack just arrived
    Jack is working
    Bob is working
    Jack is working
    Bob is working
    Jack is working
    Bob is working
    Bob just left because he said : You did a mistake!
    Jack just Left

