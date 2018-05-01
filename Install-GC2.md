It is easiest to run GC2 using [Docker](https://docs.docker.com/linux/step_one/). After Docker is up and running, fetch the install, start, update and migrate scripts and run them.

First you need to build the gc2core image on your server:

    git clone https://github.com/mapcentia/dockerfiles.git
    docker build -t mapcentia/gc2core:gdal dockerfiles/gc2core/gdal/.
    docker build -t mapcentia/gc2core dockerfiles/gc2core/php7/.

Get the scripts.

    curl https://raw.githubusercontent.com/mapcentia/dockerfiles/master/scripts/get.sh | bash

Run the install script.   

    bash scripts/gc2/install.sh

Run the start script. The start script runs in the foreground and exits if a container stops. You can let a process manager like Systemd run the script. Use the "-d true" flag if you want the script to exit right away without checking containers (daemonize). 
   
    bash scripts/gc2/start.sh  
or

    bash scripts/gc2/start.sh -d true  

Update GC2 source code with latest. The script will pull from Git and process html and JavaScript for production use.   

    bash scripts/gc2/update.sh

Run database migrations. In most cases it's not necessary to migrate after an update, but it's best to run the script to be sure.     

    bash scripts/gc2/migrate.sh  