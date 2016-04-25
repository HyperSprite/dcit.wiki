##Startup
The database, log location and userdata locations will be created at startup.
Here are the commands for each environment:

Production:   
```bash
NODE_ENV=production node dcit
```
Development:
```bash
node dcit.js
```
Test
```bash
NODE_ENV=test node dcit
```

####Nodemon
>In any of the above, you could replace node with [nodemon](https://www.npmjs.com/package/nodemon). I highly recommend nodemon if you are making changes, it will reload the app anytime you change a ```.js``` file.

####PM2
>In production I recommend [PM2](https://www.npmjs.com/package/pm2). It will monitor and restart your processes, cluster your app and log everything. There is a PM2 config file in the root directory that should help get that going. 

Once DCIT is running, open a browser and go to https://localhost:3000 