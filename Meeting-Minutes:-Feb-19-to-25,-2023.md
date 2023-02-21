# Feb 21

## Meeting Minutes for Database Brainstorming
_Note: All names should be lower case_

[Link to Database](https://console.firebase.google.com/u/1/project/capturetheqr/overview)

### player
* Document ID - is the username 
* lastname - String
* firstname - String
* phoneNumber - String
* highScore - Number

### qrcode
* Document ID - is the QR Code Content
* qrName - String 
* qrScore - Number
* qrVisual - String
* qrComments - Map 
* qrlocation - Geopoint
* qrPlayersScanned - Array
1. stores username so it can map back to the players
* qrComments - array of strings. The array of input is separated by commas. Any commas in the user message are escaped when they are taken in. This allows us to distinguish between user input and the delimitator. 
* qrImages - Map- (Key: permalink - String, Value: username - String)








