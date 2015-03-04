GC2 uses Grunt to automatically update source and do database migration.  

Just run these commands:  

Change dir  
`cd /var/www/geocloud2/`  
    
Update and process source files   
`sudo grunt production ` 
  
Run database migrations  
`sudo grunt migration `  
  
If it has been a while since your last update you have to do this to install the Grunt stuff:  
  
Install Nodejs and Grunt  
`sudo apt-get install npm`  
`sudo npm install -g grunt-cli`  
`sudo ln -s /usr/bin/nodejs /usr/bin/node`  
  
Make sure you are at the GC2 folder root  
`cd /var/www/geocloud2/`  
  
Update source from Git  
`sudo git reset --hard && git pull && npm install`  

