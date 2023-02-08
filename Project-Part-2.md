# Product Backlog:
All product backlog can be found [here](https://github.com/orgs/CMPUT301W23T40/projects/1) in form of a project board. 


# User Interface Mockups and Storyboard Sequences
need to fill this out  (❁´◡`❁)

# Object-Oriented Analysis
To complete our OO Analysis, we have implemented CRC cards to easily identify the responsibilities and collaborators of each class

## Player
### Part of the player
| Responsibilities | Collaborators|
| --- | --- |
| Can view QR |QR Code |
| Can add QR |QR Code |
| Can remove QR | QR Code |
| Can edit QR | QR Code|
| Can search for QR codes | QR Code |
| Can search for other players |PlayersList |
| Can comment on QR codes | Player, Scoreboard |
| Scan the QR code| QR Analyzer, Camera|
| Can record geolocation| Location|
| Can take photo of QR code object or location| Photo , Camera |


## User Account
### 
| Responsibilities | Collaborators|
| --- | --- |
| Has a username/ contact information |Player|
| Has a device of the user | Player |

## Players List
### 
| Responsibilities | Collaborators|
| --- | --- |
| Has a list of players |Player|

## Camera
### 
| Responsibilities | Collaborators|
| --- | --- |
| Scan the QR | Player|
| Communicate the information back | QR Analyzer, QR Code |
| Take pictures | PicturesLibrary|
| Show the SavePicFragment| SavePicFragment|
| Show the SaveGeoLocationFragment| SaveGeoLocationFragment|

## SavePicFragment
### 
| Responsibilities | Collaborators|
| --- | --- |
| Ask the player if the player wants to save the picture| Player|
| Send the picture to the PhotoLibrary if the user allows| PicturesLibrary|

## PicturesLibrary
### 
| Responsibilities | Collaborators|
| --- | --- |
| Has the picture of the QR code| Camera, Player|


## SaveGeoLocationFragment
### 
| Responsibilities | Collaborators|
| --- | --- |
| Ask the player if they want to save the location| Location|
| Save the location if the user allows| Location|


## QR Analyzer 
### 
| Responsibilities | Collaborators|
| --- | --- |
| Get information from the camera | Player, Camera|
| Score the QR | QR code |
| This class will assign a human readable name to the QR code scanned| QR code |
| This class will create a visualization for the QR | QR code |

## Location
### 
| Responsibilities | Collaborators|
| --- | --- |
| Get the location of the QR by communicating with API | Camera|
| Save/maintain information about the geolocation | |
| Track the real time geolocation | Player |




## QR Code
### 
| Responsibilities | Collaborators|
| --- | --- |
| Save the name of the QR |QR Analyzer |
| Save the geolocation | Player, Location |
| Save the visualization |QR Analyzer |
| Save the player name(s) |PlayerList |
| Save the QR score | Scoreboard |
|Save the comments associated with the QR |Player |

## SearchUser
### 
| Responsibilities | Collaborators|
| --- | --- |
| Search by the player name(s) | PlayerList |


## SearchQR
### 
| Responsibilities | Collaborators|
| --- | --- |
| Search by the geolocation | Location |
| Show the geolocation of nearby geolocation| Location |


## Scoreboard
### 
| Responsibilities | Collaborators|
| --- | --- |
| Show the scores of all users | PlayerList |
| Display the highest score| QR Code  |
| Has list of scanned QR codes| QR Code  |
| Calculate approximate ranking of the user| Player  |
| Show the approximate ranking of the user| Player |

## PictureLibrary
### 
| Responsibilities | Collaborators|
| --- | --- |
| Store the pictures taken by the player | Photo, Player |

## Photo
### 
| Responsibilities | Collaborators|
| --- | --- |
| Photo taken by the player | Player |




