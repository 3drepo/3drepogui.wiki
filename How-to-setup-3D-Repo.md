First of all you need to get a copy of our GUI (releases can be found [here](https://github.com/3drepo/3drepogui/releases)) Note that if you are on windows 7, you may have to  install [OpenSSL](https://slproweb.com/products/Win32OpenSSL.html) and/or [VS redistribution package](https://www.microsoft.com/en-gb/download/details.aspx?id=40784) to get it to work. Currently we only have releases for windows so if you are on a different platform you will have to compile the gui from scratch. The README in the repository + the travis file may give you some pointers on how to do that. 

* Once you have that, you will need a database. Get yourself a copy of [MongoDB](https://docs.mongodb.org/manual/installation/#tutorials) and set it up as instructed.
* Once you have a mongoDB instance running, you can connect to it (typically it will be on localhost:27017).
* You can then import your model onto the GUI and save it into the database (drag and drop onto the gui, wait for it to load and visualise, click commit and fill in the blanks)
* Create a user account for yourself under Repository -> Access Manager.
* Create a role to grant access(permissiosn tab) to your project in access manager 
grant the role to your user
* Download a copy of our webserver code, 3D Repo.io
* Detailed instructions on how to setup the server is in the README
* you will need a user account setup in the database with admin rights to run the server (you can use the access manager in the GUI to do that)
* once you have the server running, log in with the user account you created with access privilege to the project you commited, and you should be able to see it on your dashboard.