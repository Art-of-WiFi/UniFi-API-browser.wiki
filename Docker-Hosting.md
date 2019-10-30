If you want to host Unifi-API-Browser in a docker container you will need choose a base image that includes (or allows you to add):

* php 
* php-session 
* php-curl 
* php-tokenizer 
* git

Alternatively you can use these pre-created container from dockerhub <https://hub.docker.com/r/scyto/unifibrowser> this docker hub tag support most linux architectures.

If you have any questions or feedback on the pre-created containers please submit a ticket to <https://github.com/scyto/docker-UnifiBrowser>