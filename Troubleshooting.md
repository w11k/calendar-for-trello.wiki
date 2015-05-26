# mobile deployment


### Error: Current working directory is not a Cordova-based project.

If you receive an error like this while running phonegap/cordova run/build make sure you run the command in the mobil folder of your project. If the error still occurs make sure that the Symlink for the mobil/www folder is up. To verify simply run:

`grunt dist`
