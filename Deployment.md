# Deployment to the Drawshield.net Server

The draw-code codebase is primarily intended for use on the DrawShield heraldry creation website, which is hosted on an Amazon AWS Lightsail instance. The current deployment process is crude, but simple:

* Login to the AWS server via SSH (contact Karl for credentials)
* cd /var/www/html/include
* git pull

And that’s it!

There is a post-action hook which places the shortened git version id into a file where it is picked up the program and displayed in the lower right corner of the generated shield image.

## Potential Improvements 

1) Is it possible to use github actions to trigger this process in response to something happening there? Possibly need some sort of release process...?

2) Can we TBD...