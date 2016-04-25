##Install
You will need Node 4.x, NPM 3.x and Mongodb 3.2 installed and working. 
```bash
Git clone (the URL)
cd dcit
npm install
```
###Setup Mongodb, Cookie secret and file locations. 

``` credentials.js ```

First setup your credentials file. For testing you could simply rename ```credentials-file-example.js``` to ```credentials.js``` in the root of the app folder. 

If you are using a remote mongodb instance or would like different DB names, etc., you would edit those settings here. 

Here is where you would define different databases for production, development and test. Provided the connection string is correct, the database will be created when the app is run for the first time.

This file also contains your log and userdata directorie locations.
The example has these created one level higher than the app root directory. This was done to keep the code separate from changing files. Change the path to your requirements in the file and they will be created on startup. 