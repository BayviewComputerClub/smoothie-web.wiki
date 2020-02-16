This tutorial shows uses Docker with Portainer to setup Redis and Mongo, but you can install with any other way. 

## Installation
1. Install [Docker](https://www.docker.com/).<br>
    _Windows users: you'll want to setup Docker in “Linux containers” mode._
2. Install [Portainer](https://portainer.io) in a terminal:
    ```shell script
    docker volume create portainer_data
    docker run -d -p 8000:8000 -p 9000:9000 --name=portainer --restart=always -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data portainer/portainer
    ``` 
3. Go to Portainer at [localhost:9000](http://localhost:9000). An electron app is also available on the [AUR](https://aur.archlinux.org/packages/portainer-desktop/).
4. Set a username and password. Don't forget this, you'll need it to login in the future.
5. In Portainer, go to `App Templates` on the sidebar.
6. In the list of app templates, click Mongo. A config dialog should pop up at the top of the page.
7. Give the container a name if you'd like, and click `Show advanced options`. Under `Port mapping`, copy the port from `container` to `host`.
8. Leave everything else as-is unless you know what you're doing, and deploy the container.
9. Repeat 6-8 for Redis.

### Build from source
1. Install gradle, and in a terminal, run:
    ```shell script
    gradle wrapper
    ```
2. Clone smoothie and run it:
    ```shell script
    git clone https://github.com/BayviewComputerClub/smoothie-web.git
    cd smoothie-web
    chmod +x run.sh
    ./run.sh # If debugging use ./run.sh --debug
    ```

### Use precompiled JAR
1. [Download the JAR :coffee:](https://github.com/BayviewComputerClub/smoothie-web/actions?query=workflow%3A%22Smoothie-Web+JAR+Build%22)
2. If you want, make an `application.properties` file in the same folder as the JAR. See [application.properties](#applicationproperties) below.
3. Run the JAR. You can use the command:
    ```shell script
    java -jar smoothie-web.jar # add --debug flag to debug
    ```
#### Go to http://localhost:8080/ to use smoothie-web.