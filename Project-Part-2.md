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
| Can record geolocation| Locationtracker|
| Can take photo of QR code object or location| Photo, Camera |


## User Account
### 
| Responsibilities | Collaborators|
| --- | --- |
| Record the username/ contact information |Player|
| Record the device of the user | Player |

## Location Tracker
### 
| Responsibilities | Collaborators|
| --- | --- |
| Record the location of QR code |Player, Camera|
| Record real time location of the player | Player |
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
| Ask the player if they want to save the picture| |
| Send the picture to the Photo Lib if the user allows| |

## SaveGeoLocationFragment
### 
| Responsibilities | Collaborators|
| --- | --- |
| Ask the player if they want to save the location| LocationTracker|
| Save the location if the user allows| LocationTracker|


## QR Analyzer 
### 
| Responsibilities | Collaborators|
| --- | --- |
| Get information from the camera | Player|
| Score the QR | Camera |
| This class will assign a human readable name to the QR code scanned| |
| This class will create a visualization for a QR | |

## Location
### 
| Responsibilities | Collaborators|
| --- | --- |
| Get the location of the QR by communicating with API | QR Analyzer|
| Save the geolocation | Camera |
|  | |


## QR Code
### 
| Responsibilities | Collaborators|
| --- | --- |
| Save the name of the QR | |
| Save the geolocation |  |
| Save the visualization | |
| Save the player name(s) | |
| Save the QR score | |
|Save the comments associated with the QR | --- |

## SearchUser
### 
| Responsibilities | Collaborators|
| --- | --- |
| Search by the player name(s) | |


## SearchQR
### 
| Responsibilities | Collaborators|
| --- | --- |
| Search by the geolocation |  |
| Show the geolocation of nearby geolocation|  |


## Scoreboard
### 
| Responsibilities | Collaborators|
| --- | --- |
| Show the scores of all users |  |
| Display the highest score|  |
| Calculate approximate ranking of the user|  |
| Show the approximate ranking of the user|  |

## PictureLibrary
### 
| Responsibilities | Collaborators|
| --- | --- |
| Store the pictures taken by the  |  |




