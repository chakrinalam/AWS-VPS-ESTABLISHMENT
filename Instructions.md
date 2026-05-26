HOW TO CHECK THAT OUR WEB SERVER NAMED CADDY IS RUNNING SUCCESSFULLY ON OUR VPS.

1. create an instance in ec2 
2. the .pem file should be saved in your c./ users or the folder which is your system default. 
3. connect it after initializing 
4. in the SSH client copy the command available
5. now open the terminal in your windows and paste the command that you have copied in the SSH Client.
6. now you have connected to your VPS shell
7. now do the sudo apt update and sudo apt upgrade commands in the terminal.
8. now you need a web server so we will use caddy (other option is ngnix which is complex).
9. open the caddy website in your chrome
10. install caddy in the ubuntu terminal studying from the website
11.  then click the pubic ipV4 link that is available in your aws instance that you have created.
12. then a new page will be opened, now in the page opened remove the s from the https in the url of the web page.
13. now you will be seeing the homepage of caddy in the url that you have opened.
