# The configuration file of Ribs

In this file you will find a lot of parameters : 
- Constants for BDD connexion
- Constants for the routing
- Constant for the website's key

## Information on BBD connexion and image root

Description of the method that is used ton connect to the BDD.

First of all, we test if we are on a local server or not to define parameters for each server.

### Constants for BDD connexion
- DB_TYPE : define the type of BDD like MySQl, PostgreSQL...
- DB_NAME : define the name of the BDD which we are going to use
- DB_USER : the name of the user who is used to connect to the BDD
- DB_PASS : the password which is used to connect to the BDD
- DB_HOST : the adress of the server which host the BDD

### Constants for image root
- IMGROOT : define the url to images which are added by users
- ROOTCKFINDER : define the root for images and files which are added by using ckfinder

## Other informations

### Other root contants

The ohter contants are used to call controllers or require files.
The contants wthis the keyword web are used only to call controllers or images.

### CLEF_SITE constant

This constant is used to identify if the session belong to this website
