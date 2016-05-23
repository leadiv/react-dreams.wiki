## Babel
The babel configuration was added to manage babel's plugins and presets right in the package. It was set up with env so that different environments could be managed as well.

## Scripts
So while developing there is only one script command you need to know: `npm start`. The other scripts are just supporting that one. The scripts make lots of use of [parallelshell](https://github.com/keithamus/parallelshell) to run multiple tasks at once.

**start**: Starts up the environment in development mode. Will clean out the dist folder then run a clean build of all the files. Once that is finished then it will start the server while running the watch in parallel. The build step may seem redundant (and adds start up time) since we are running the watch at the end. But I found running watch and start in parallel without an initial build caused lots of initial errors. So instead of creating lots of false positives on start up. I just did a clean build before moving on to starting the server with watch in parallel

**build**: Compiles all the javascript files found in src into dist and copies all the css, sass, and images into dist.

**watch**: The tasks to watch while developing. Compiles all the javascript files found in src into dist and copies all the css, sass, and images into dist. Also watches for any new changes in src and pushes just the changes into src.

**clean**: Removes the dist directory and recreates it with an empty public directory.

**build:transpile**: Compiles all the javascript in src into dist.

**build:resources**: Copies all the css, sass, and images into dist.

**watch:transpile**: Will compile all the javascript files found in src and then watch for any changes in the javascript files in src and recompile them into dist.

**watch:resource**: Uses nodemon to watch any scss, css jpg, gif or svg files. If any of them changes then an rsync command is ran to copy just the changes from src into dist.

**start:server**: Starts the server from dist.