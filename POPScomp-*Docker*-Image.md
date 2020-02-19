## What is *Docker*?
Think of *Docker* as a minimal virtual machine that runs only the processes that are needed for a given application, here POPScomp.

## Prerequisites
You need to install *Docker* on your operating system.  

## Downloading
```shell
docker pull eu.gcr.io/high-hue-217311/popscomp:3.1.2
```

## List Docker images
```shell
docker images
```
```txt
-># REPOSITORY                             TAG                 IMAGE ID            CREATED             SIZE
->eu.gcr.io/high-hue-217311/popscomp     3.1.2               4326210b7293        6 minutes ago       1.94GB
```

## Initialise *Docker* container
```shell
docker run -e USERID=1000 -e PASSWORD=<my_passwd> --rm -p 8787:8787 4326210b7293
```
Use your own USERID and choose your own password as <my_passwd>.

## Access POPScomp App
Open a Web browser and enter the following URL address:
```html
http://localhost:8787/
```
That opens a login screen on the browser.
Type *rstudio* in the user field and what your above <my_passwd> in the password field.
You should see the POPScomp interface.
If in doubt, compare it to the interface of the [POPScomp server](http:popscomp.org:3838).

