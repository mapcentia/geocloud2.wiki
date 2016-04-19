It is easiest to run GC2 using [Docker](https://docs.docker.com/linux/step_one/). After Docker is up and running, fetch the install, start, update and migrate scripts and run them.

    # How to run GC2 Docker containers

    # Get the install script
    wget -O install.sh - https://raw.githubusercontent.com/mapcentia/dockerfiles/master/scripts/install.sh
    wget -O start.sh - https://raw.githubusercontent.com/mapcentia/dockerfiles/master/scripts/start.sh
    wget -O update.sh - https://raw.githubusercontent.com/mapcentia/dockerfiles/master/scripts/update.sh
    wget -O migrate.sh - https://raw.githubusercontent.com/mapcentia/dockerfiles/master/scripts/migrate.sh

    # Run the install script.
    bash install.sh

    # Run the start script.
    bash start.sh

    # Update GC2 source code with latest
    bash update.sh

    # Run database migrations
    bash migrate.sh  