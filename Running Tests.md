# Testing Revisit-Server with Mocha

All unit tests are defined in the test folder. Mocha automatically runs every js file in this folder when started. 

Install mocha locally or globally, if done globally the path to mocha is not needed as it will be installed somewhere in your default path.
````
npm install mocha
````
## Running tests manually 

Mocha by default runs all js files in the test directory
````
./node_modules/.bin/mocha
````
To run it on a specific file, list the path explicitly
````
./node_modules/.bin/mocha test/basic.js 
````

## Running the tests with make

There is a Makefile defined in the top level directory for the project. Currently only two operations are defined, test and test-w. test-w will run the tests again after any change to the files.
````
make test
````
````
make test-w
````

## Running tests with node package manager

The make command is saved into package.json as test. This will like make, run everything in the test folder.
````
npm test
````