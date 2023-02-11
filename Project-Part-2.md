# Product Backlog:
All product backlog can be found [here](https://github.com/orgs/CMPUT301W23T40/projects/1) in form of a project board. 


# User Interface Mockups and Storyboard Sequences
need to fill this out  (❁´◡`❁)

# Object-Oriented Analysis
To complete our OO Analysis, we have implemented CRC cards to easily identify the responsibilities and collaborators of each class

## Player
###
| Responsibilities | Collaborators|
| --- | --- |
| Can view QR |QR Code |
| Can add QR |QR Code |
| Can remove QR | QR Code |
| Can search for QR codes | QR Code |
| Can search for other players |---|
| Can comment on QR codes | Player, Scoreboard |
| Scan the QR code| QR Analyzer, Camera|
| Can record geolocation| Map|
| Can take photo of QR code object or location| Photo , Camera |
| Has a username/ contact information |---|
| Has a device of the user |---|



## Camera
### 
| Responsibilities | Collaborators|
| --- | --- |
| Scan the QR | Player|
| Communicate the information back | QR Analyzer, QR Code |
| Take pictures | QR Code|
| Show the SavePicFragment| SavePicFragment|
| Show the SaveGeoLocationFragment| SaveGeoLocationFragment|

## SavePicFragment
### 
| Responsibilities | Collaborators|
| --- | --- |
| Ask the player if the player wants to save the picture| Player|
| Attach the picture to the QR Code | QR Code|


## SaveGeoLocationFragment
### 
| Responsibilities | Collaborators|
| --- | --- |
| Ask the player if they want to save the location| Map|
| Save the location if the user allows| Map|


## QR Analyzer 
### 
| Responsibilities | Collaborators|
| --- | --- |
| Get information from the camera | Player, Camera|
| Score the QR | QR code |
| This class will assign a human readable name to the QR code scanned| QR code |
| This class will create a visualization for the QR | QR code |

## Map
### 
| Responsibilities | Collaborators|
| --- | --- |
| Get the location of the player and QR code|Player|
| Save/maintain information about the geolocation | ---|
| Search QR by the geolocation | ---|
| Show the geolocation of nearby QR|---|




## QR Code
### 
| Responsibilities | Collaborators|
| --- | --- |
| Save the name of the QR |QR Analyzer |
| Save the geolocation | Player, Map |
| Save the visualization |QR Analyzer |
| Save the QR score | Scoreboard |
|Save the comments associated with the QR |Player |

## SearchUser
### 
| Responsibilities | Collaborators|
| --- | --- |
| Search by the player name(s) | Player |

## Scoreboard
### 
| Responsibilities | Collaborators|
| --- | --- |
| Show the scores of all users | --- |
| Display the highest score| QR Code  |
| Has list of scanned QR codes| QR Code  |
| Calculate approximate ranking of the user| Player  |
| Show the approximate ranking of the user| Player |



## Photo
### 
| Responsibilities | Collaborators|
| --- | --- |
| Photo taken by the player | Player |




