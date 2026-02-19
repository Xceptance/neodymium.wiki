> <span style="font-size: 25px; color:red"><strong>The Neodymium documentation has been relocated. You can now find the complete documentation <a href="https://docs.xceptance.com/neodymium/">here</a>, and the specific Posters Demo Store page <a href="https://docs.xceptance.com/neodymium/miscellaneous/posters-demo-store/">here</a>.</strong></span>

Posters is a demo store made by Xceptance. It's a simple fake web shop that is fully functional. The shop is part of Xceptance Load Test ([XLT](https://www.xceptance.com/en/xlt/download.html)) the test automation and load test tool.

In order to run the posters store you need to download and extract an XLT copy.

### How to start posters
Navigate on the command line to the extracted XLT folder. Then navigate to ./samples/app-server/bin folder. Now execute either `start.cmd` (Windows) or `start.sh` (Linux, MacOs) and wait for the process to finish loading.
You can now open the posters store in your browser by navigating to [https://localhost:8443/posters/](https://localhost:8443/posters/)

**NOTE**: on Linux/MacOs you might need to set the executable flag for start.sh before you can run the script
### Stopping posters
Just press `Ctrl + C` and wait for the server to stop.
## Maintenance
### Reset database
To reset the database stop the server and delete the ./samples/app-server/data folder. After that start the server again. That will recreate the database with default values.
### Delete log files
The posters store create log files which are located in ./samples/app-server/logs folder. You can delete them while the server is stopped to free disk space.
### John Doe
There is a preset user named "John Doe" with email address "john@doe.com" in the shop's database (password: "topsecret")
