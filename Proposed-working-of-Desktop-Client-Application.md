## What data should be collected?
* Timelog (when user click on the start and end button, that should be logged)
* Mouse and Keyboard Activity (on each key press or mouse move, activity should be logged)
* Screen shots will be taken periodically according a variable defined called ScreenShot Frequency. It can be set by team manager but should not underflow a minimum threshold.

## Security
* Team Login will be disabled on client application.
* User will login via username and password.
* Ideally faceId or thumbId or any biometric verification should be added.
* Temparing with software should be be detected and action should be taken.
* Spoofing should be detected and action should be taken.
* There should be hourly limit set.
* Local files should be encrypted.
* Local DB should be encrypted.

## Offline First
* User should be able to work offline.
* User should not loose his work even if he has been out of internet vicinity for a long time.
* User should be able to know how much data needs to be synced. 
* Data recovery should possible in case the user can not come online or system error occurred.

## Efficiency (Time and Space)
* The app should not create too many file or too big files. 
* User space should be cleaned after syncing meaning that ideally, no extra space should be required to store local files on the client computer.
* The app should not use the network or disk excessively. A policy should be created so that user work should not be disturbed.