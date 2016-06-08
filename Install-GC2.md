It is easiest to run GC2 using [Docker](https://docs.docker.com/linux/step_one/). After Docker is up and running, fetch the install, start, update and migrate scripts and run them.

    # Get the scripts
    wget -O install.sh - https://raw.githubusercontent.com/mapcentia/dockerfiles/master/scripts/install.sh
    wget -O start.sh - https://raw.githubusercontent.com/mapcentia/dockerfiles/master/scripts/start.sh
    wget -O update.sh - https://raw.githubusercontent.com/mapcentia/dockerfiles/master/scripts/update.sh
    wget -O migrate.sh - https://raw.githubusercontent.com/mapcentia/dockerfiles/master/scripts/migrate.sh

Run the install script.   

    bash install.sh

Run the start script. The start script runs in the foreground and exits if a container stops. You can let a process manager like Systemd run the script. Use the "-d true" flag if you want the script to exit right away without checking containers (daemonize). 
   
    bash start.sh  
or

    bash start.sh -d true  

Update GC2 source code with latest. The script will pull from Git and process html and JavaScript for production use.   

    bash update.sh

Run database migrations. In most cases it's not necessary to migrate after an update, but it's best to run the script to be sure.     

    bash migrate.sh  