## Install MongoDB

You'll need mongo installed locally. Use your favorite package manager, or get it here: http://www.mongodb.org/downloads

## Install NodeJS

The server runs on nodejs and uses npm to manage dependencies. Get both of these installed locally using the package manager of your choice, or grab them and install manually here: http://nodejs.org/

## Get the Code

Clone the repo and install the dependencies:

```bash
$ git clone https://github.com/SEL-Columbia/Revisit-Server.git
$ cd Revisit-Server
$ sudo npm install
```

## Load the Test Data

Start up the mongo daemon:

```bash
$ mongod
```

In another terminal window, import the test data found at `data/nyc.json`:

```bash
$ mongoimport -d sel -c facilities data/nyc.json
```

## Start the Server!

You should now be able to start up the server:

```bash
$ node server.js
```

Viola! You should now have the Revisit API running locally with test data. Try viewing some data in the browser:

[http://localhost:3000/api/v0/facilities.json](http://localhost:3000/api/v0/facilities.json)

If you want to view the logs (via [bunyan](https://github.com/trentm/node-bunyan)) in a nicer format, you can pipe the output to bunyan and specify your desired log level:

```bash
$ node server.js | bunyan -l INFO
$ node server.js | bunyan -l DEBUG
$ node server.js | bunyan -l ERROR
```

This assumes you have bunyan installed globally via npm (`sudo npm install -g bunyan`).