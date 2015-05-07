GC2 uses Grunt to automatically update source and do database migration.  

Just run these commands:  

Change directory  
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
  
Change directory  
`cd /var/www/geocloud2/`  
  
Update source from Git  
`sudo git reset --hard && sudo git pull && sudo npm install`  
  
And you are ready to use Grunt.