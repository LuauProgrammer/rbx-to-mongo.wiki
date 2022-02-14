Welcome to the official wiki for the rbx-to-mongo ROBLOX module. Here you can find documentation for all the functions in the package. <br /><br />

# Preparing your resources
The first course of action is to prepare your <a href="https://docs.atlas.mongodb.com/">database</a>. Once you’ve provisioned your database, head on over to Data API

![image](https://user-images.githubusercontent.com/80683639/153791197-5db6813f-d6d6-4b86-9fcb-1d2e3c669614.png)

Next, lets select our data sources that we want to be accessible. After that, create an API key and DO NOT SHARE IT WITH ANYONE ELSE!. Copy your key and keep it somewhere safe.

![image](https://user-images.githubusercontent.com/80683639/153791361-7a366e92-eb7c-4695-bd64-ae4f50e78aa2.png)

Make sure you also copy the URL endpoint, as we will need it.

![image](https://user-images.githubusercontent.com/80683639/153791469-c221da46-4be7-40a2-b925-3d90178650b2.png)

Okay! You’ve successfully prepared all your materials. Good job! Now let's require the module from the web.

```lua
local Module = require(8772252865)
```

Let's move onto the next section now.

**IMPORTANT: YOU NEED A SMALL AMOUNT OF KNOWLEDGE WITH MONGODB & LUAU TO USE THIS PROPERLY**