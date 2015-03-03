## Getting Started
We want you to have an easy time while starting to use Angular. We've put together the following steps on your path to becoming an Angular expert.
*      Read the [conceptual overview](https://docs.angularjs.org/guide/concepts).
       Understand Angular's vocabulary and how all the Angular components work together.
*      Do the [AngularJS Tutorial](https://docs.angularjs.org/tutorial/).
       Walk end-to-end through building an application complete with tests on top of a node.js web server. Covers every major AngularJS feature and shows you how to set up your development environment.
*      Download or clone the [Seed App project template](https://github.com/angular/angular-seed).
       Gives you a starter app with a directory layout, test harness, and scripts to begin building your application.

## Including angular scripts from the Google CDN
The quickest way to get started is to point your html `script` tag to a Google CDN URL. This way, you don't have to download anything or maintain a local copy.


There are two types of angular script URLs you can point to, one for development and one for production:
*     angular.js — This is the human-readable, non-minified version, suitable for web development.
*     angular.min.js — This is the minified version, which we strongly suggest you use in production.

To point your code to an angular script on the Google CDN server, use the following template. This example points to the minified version 1.3.12:

<html ng-app>

    <head>

      <title>My Angular App</title>

      <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.3.12/angular.min.js"></script>

    </head>

    <body>

    </body>

  </html>

## Downloading and hosting angular files locally
This option is for those who want to work with angular offline, or those who want to host the angular files on their own servers.

If you navigate to http://code.angularjs.org/, you'll see a directory listing with all of the angular versions since we started releasing versioned build artifacts (quite late in the project lifetime). Each directory contains all artifacts that we released for a particular version. Download the version you want and have fun.

## Building 
Clone your Github repository:
`git clone "git@github.com:<github username>/angular.js.git"`

Go to the [AngularJS](https://angularjs.org/) directory:
`cd angular.js`

Add the main [AngularJS](https://angularjs.org/) repository as an upstream remote to your repository:
`git remote add upstream "https://github.com/angular/angular.js.git"`

Install node.js dependencies:
`npm install`

Install bower components:
`bower install`

Build [AngularJS](https://angularjs.org/):
`grunt package`

## Running a Local Development Web Server
* To start the web server, run:
`grunt webserver`

* To access the local server, enter the following URL into your web browser:
`http://localhost:8000/`
By default, it serves the contents of the [AngularJS](https://angularjs.org/) project directory.

* To access the locally served docs, visit this URL:
`http://localhost:8000/build/docs/`

