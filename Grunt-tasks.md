grunt is a task runner for node.js. 
# Install steps
1. Ensure that you have nodejs installed from http://nodejs.org/ 
1. Install grunt using > `npm install –g grunt-cli`
1. Ensure that you are in the build directory of the project.
1. Install the dependencies listed in package.json using > `npm install`
1. Run all tasks using > `grunt`

## running individual tasks
1. Run static checks using > `grunt jshint` 
1. Run test suites and code coverage using > `grunt jasmine` 
1. Run minification using > `grunt uglify` 

# Tasks
There are several grunt tasks configured for dash.js.

## Minification
The uglify grunt task will create `dash.min.js` from all the js files in the app subdirectories.

## Static checks (lint)
The jshint task will report code that does not conform to the settings specified in `.jshintrc`

## Test specs
The jasmine task will run unit and functional tests on the code and produce a coverage report (using istanbul).

