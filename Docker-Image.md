## What is *Docker*?
Think of a *Docker* container as a minimal virtual machine that runs only the processes that are needed for a given application, here POPScomp. The advantage of using *Docker* is that you can run the software on your own computer without having to go through a multi-step installation procedure. It suffices to download and run the *Docker* image.

## Prerequisites
You need to have *Docker* installed on your computer.  

## Downloading the POPScomp *Docker* image
You can now pull the POPScomp image from the *Docker Hub*
(https://hub.docker.com/repository/docker/jkleinj150999/popscomp/) to your computer.
Tag 'newest' is an example, please replace that with the latest tag name if different!
```shell
docker pull jkleinj150999/popscomp:newest
```

## List local *Docker* images
```shell
docker images
## REPOSITORY               TAG      IMAGE ID       CREATED         SIZE
## jkleinj150999/popscomp   newest   43fb4b2e1970   6 minutes ago   2.83GB
```

## Initialise the POPScomp *Docker* container
The simplest way to start a container from the image is:
```shell
docker run -p 3838:3838 popscomp
```
On a Mac the equivalent comand is:
```shell
docker run --platform linux/amd64 -p 3838:3838 popscomp
```

For a password-protected launch of the container:
```shell
docker run -e USERID=1000 -e PASSWORD=<my_passwd> --rm -p 8787:8787 43fb4b2e1970
```
Use your own USERID and choose your own password as <my_passwd>.
The '8787' is the port number under which the application runs on your computer.
The last number (here '43fb4b2e1970') is the 'IMAGE ID' that has been listed under 'docker image ls'.

## Accessing the POPScomp *Shiny* App
Open a Web browser and enter the following URL address (depending what has been chosen above):
```html
http://localhost:3838/
```
or
```html
http://localhost:8787/
```
That opens a login screen on the browser.
For the passwrd-protected run, type *rstudio* in the user field and your above <my_passwd> in the password field.

