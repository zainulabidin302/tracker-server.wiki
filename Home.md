

# Overview
## Table of Content
* Introduction
* [Proposed working of Desktop Client](https://github.com/zainulabidin302/tracker-server/wiki/Proposed-working-of-Desktop-Client-Application)
## Introduction
## API
The api directory contains the code which will be used by web client and desktop client. Each file represent a single end point. This can change in future but currently this is the best way to work with the project at a fast pace. Each file must include a file called connection.php which will create a mysql session + add some common functions which can help in apis.

## Front End
The web client is a vuejs application.
* Users and Teams can login to the application
* Teams can view productivity report of all its members.
* Teams can view developer per unit cost.
* User can view him used applications, activity, screenshot timeline and so on.

## Desktop App
The following shows the proposed working for desktop application. 
* Developers or Users will need to install the application on their client. (Windows Currently)
* Developer will need to click on start button to start tracking.
* When he finishes working, he will click End to stop his session.
* The application will periodically update the server on client's progress.
* Currently the desktop app should check every minute and update new data to server if the user has
* started tracking.
      