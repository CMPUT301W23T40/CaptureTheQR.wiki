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
| The player can view QR |QR Code |
| The player can add QR |QR Code |
| The player can remove QR | QR Code |
| The player can edit QR | QR Code|
| The player can search for QR codes | QR Code |
| The player can search for other players |Players |
| The player can comment on QR codes | Scoreboard |
| Scan the QR code| QR Analyzer, Camera|
| Share and record geolocation| Location tracker|


## User Account
### 
| Responsibilities | Collaborators|
| --- | --- |
| Record the username/ contact information | --- |
| Record the device of the user | --- |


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
| Ask the player if they want to save the picture| C2|
| Send the picture to the Photo Lib if the user allows| C2|

## SaveGeoLocationFragment
### 
| Responsibilities | Collaborators|
| --- | --- |
| Ask the player if they want to save the location| C2|
| Save the location if the user allows| C2|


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




