GC2 uses Grunt to automatically update source and do database migration.  

Just run these commands:  

`cd /var/www/geocloud2/`  
    
Update and process source files   
`sudo grunt production ` 
  
Run database migrations  
`sudo grunt migration `  
  
If it has been a while since your last update you have to do this to install the Grunt stuff:  
  
`cd /var/www/geocloud2/`   
  
`sudo git reset --hard && git pull && npm install`  

