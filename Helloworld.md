    require('rasmoon')

    HelloWorld = {
       Name = "HelloWorld",
       Update = function()
                      print("Hi everyone")
                end
    }

    RasMoon.App.New(HelloWorld)
    RasMoon.App.Start("HelloWorld")
    RasMoon.Start()

Here is a basic Helloworld program.