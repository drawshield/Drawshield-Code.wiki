# Architecture Overview



# Deployment to the Drawshield.net Server

The draw-code codebase is primarily intended for use on the DrawShield heraldry creation website, which is hosted on an Amazon AWS Lightsail instance. The current deployment process is crude, but simple:

1 Login to the AWS server via SSH (contact Karl for credentials)

2 Execute the following bash commands:

```bash
cd /var/www/html/include
git pull
```

And that’s it!

There is a post-action hook which places the shortened git version id into a file where it is picked up the program and displayed in the lower right corner of the generated shield image.

## Potential Improvements 

1 Is it possible to use github actions to trigger this process in response to something happening there? Possibly need some sort of release process...?

2 Can we set up one (or more?) test environments on the server as well? This could be selected by a tickbox (or a dropdown?) in the preferences pane which would direct the AJAX query to /include-test/drawshield.php (or whatever) instead.

# Stand-alone deployment

For standalone use (e.g. as a command line application) the entirety of the 'include' folder can be placed as required, all internal paths are relative to this folder. Note that if Imagemagick is not enabled in your PHP environment a run time error will be generated if you try to save a file in a format other than SVG.