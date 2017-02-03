#MongoDB

You can download MongoDB for Windows [here](https://www.mongodb.com/download-center?jmp=nav). Community Version will do just fine.

Then, define a folder in which you'll contain your databases (we'll use C:\mongodb as an example). The installer may not define mongo commands for the windows prompt, if so, you'll want to move to the folder: "C:\Program Files\MongoDB\Server\3.4\bin" and use the .exe files from there.

To start a MongoDB server, do: 
`C:\Program Files\MongoDB\Server\3.4\bin\mongod.exe --dbpath C:\mongodb`
- Where "dbpath" is the folder in which you'll have the database.

MongoDB will make a "test" database for you the first time you input data using the shell. The shell is the "mongo.exe" file. You may review the shell documentation [here](https://docs.mongodb.com/manual/mongo/).

##Database viewer
Usually, in projects like this, you'll want to check the data from outside your application, to view it and see if it all checks out. I recommend using [Robomongo](https://robomongo.org/). Which is fairly useful.

##Extras
If you want, you can use this bat file in Windows: 
- `start /d "C:\Program Files\MongoDB\Server\3.4\bin" mongod.exe --dbpath "C:\mongodb"`

Of course you should replace the first quoted line with your actual MongoDB binaries location, and the last one with your path to the database folder.