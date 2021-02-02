# Basics
* If docker doesn't find an image locally, it will try to download it.


# Commands

## Images

* See local images
    ```sh
        $ docker images
        $ docker image ls
    ```
* Delete local images
    ```sh
        $ docker rmi <name_of_image_>:<tag>
    ```
* Download Image
    ```sh
        $ docker pull <name_of_image_>          # For latest
        $ docker pull <name_of_image_>:<tag>    # Specific Version
    ```

## Containers
* Start Hello World docker container
    ```sh
    $ docker run --name <name_of_container>  hello-world
    ```
* Download and run attached container
    ```sh
    $ docker run -it --name <name_of_container>  <image_name>
    ```
* See local containers
    ```sh
        $ docker container ls -a
    ```
* Delete container
    ```sh
        $ docker rm <name_of_container>
    ```
* Create interactive container from image without running
    ```sh
        $ docker create -it --name <container_name> <image_name> 
        # i: interactive
        # t: tty
    ```
* Start container in dettached mode
    ```sh
        $ docker start <name_of_container>
    ```
* Start container in attached mode
    ```sh
        $ docker start -ai <name_of_container>
    ```
* Start/Stop container
    ```sh
        $ docker start <name_of_container>
        $
        $ docker stop <name_of_container>
    ```
* Attach to container
    ```sh
        $ docker attach <name_of_container>
        $ # Default Ubuntu image has bare minimum
        $ apt-get update
        $ apt install curl -y
        $ curl parrot.live
        $ # This will also exit thecontainer
        $ exit
    ```
## Ports
* See mapping of container to host ports
    ```sh
        $ docker port <name_of_container>
    ```

## Force bash
* Force bash even though image defaults to something else
    ```sh
        $ docker exec -it <image_name> /bin/bash
    ```