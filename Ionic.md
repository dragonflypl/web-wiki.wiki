### Ionic Command Line Features
* start - starts a nice Ionic project
* serve - starts a local development server
* platform - configure platform targets
* build - locally build app for platform
* emilate - emilate app in simulator
* run - run app on device

### Installing Ionic
* Install node
* Install ionic: ```npm install ionic -g```
* Install cordova: ```npm install cordova -g```
* Full installation guide is available here: http://ionicframework.com/docs/guide/installation.html . Read it, as ionic required many other tools like Ant, Android SDK

### Starting a New Project
* ```ionic start myProject blank``` - use blank template
* Navigate to projects directory and run ```ionic serve```
* Quit the server. Now it is time to play with Android
* Run ```ionic platform add android``` . This command will add cordova android targets to our project
* Build app for android: ```ionic build android```
* To deploy app to real device run ```ionic run android``` . This command is also useful if you have already running emulator. If that is the case, then app will be deployed to emulator. Because stoping/starting emulator can be slow, this approach is much faster.