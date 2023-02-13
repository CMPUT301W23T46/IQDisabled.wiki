# Class: QRCode
| Responsibility  | Collaborator  |
|---|---|
|1. Store the Username associated with this QRCode   |QRCodeSeries    |
|2. Create and store the name of this QRCode   |QRCodeComments    |
|3. Calculate and store the score of this QRCode   |Player    |
|4. Assign and store the id of the image associated with this QRCode instance  | QRCodeDBActivity   |
|5. Store the geolocation of this QRCode   | QRCodeLocation   |
|   |QRCodeLocationSeries   |

# Class: QRCodeComparator
| Responsibility  | Collaborator  |
|---|---|
|1. Compare two QRCodes and determine whether they are the same. | QRCode |
|| QRCodeSeries |

# Class: HashGenerator
| Responsibility  | Collaborator  |
|---|---|
|1. Generate the hash code of the QRCode.| QRCode |
|2. Fetch the hash code of the QRCode. | LocalStore |
|3. Generate the hash code of the geolocation. ||


# Class: Scoring
| Responsibility  | Collaborator  |
|---|---|
|1. Give a score of the hash code based on the QRCode and its hash code provided.| HashGenerator |
|| QRCode |


# Class: VisualRep
| Responsibility  | Collaborator  |
|---|---|
|1. Give a visual representation based on the QRCode and its hash code provided| HashGenerator |
|| QRCode |


# Class: QRCodeSeries
| Responsibility  | Collaborator  |
|---|---|
|1. Add a new QRCode to the series  |QRCode|
|2. Retrieve the info of a QRCode from the series  ||
|3. Remove a QRCode from the series   ||
|4. Sort the QRCodes in the series by their score  |    |
|5. Calculate and store the sum of all the score in the series  | |
|6. Search for the QRCode info by username as input   ||

# Class: QRCodeComments
| Responsibility  | Collaborator  |
|---|---|
|1. Store the imageId being commented and the comment string in key-value pairs |QRCode|
|2. Search and retrieve all comments with same imageId ||

# Class: LocalStore
| Responsibility  | Collaborator  |
|---|---|
|1. Apply for getting storage permission|Player|
|2. Generate a token and store it locally. |QRCodeDBActivity|
|3. Store the images locally with their id. |Camera|
|4. Store the picture (QRCode) Player takes.||


# Class: Authenticate
| Responsibility  | Collaborator  |
|---|---|
|1. Check whether there's a token already stored locally. | LocalStore |
|2. Generate a token and store it on the local computer the first time a user signs up. | QRCode |
|3. Get access to the token and determine whether it is verified. ||
|4. Check and return whether it's the first time for someone to log in. ||

# Class: Player
| Responsibility  | Collaborator  |
|---|---|
|1. Check if this is the first time this user log in. | QRCode |
|2. Provide sign-up page if the player is logging in this app for the first time. |PlayerDBActivity|
|3. Access and check the token stored locally on the phone and compare with the token in the database.   ||
|4. Store the username of this player |    |
|5. Store the contact info for this player  | |
|6. Retrieve the player’s username and its contact info   ||


# Class: PlayerDBActivity
| Responsibility  | Collaborator  |
|---|---|
|1. Fetch Player info from the database |Player|
|2. Store Player info into the database ||


# Class: QRCodeDBActivity
| Responsibility  | Collaborator  |
|---|---|
|1. Store the image id of the QRCode |QRCode |
|2. Upload the info of the QRCode pics stored locally on the phone to the database (But not the image itself) |QRCodeSeries|
|3. Scan the QRCode and upload the info of the QRCode to the database  ||
|4. Store the username of this player |    |
|5. Present the QRCode and its info in the fragment  | |
|6. Dismiss one QRCode   ||


# Class: QRCodeLocationSeries
| Responsibility  | Collaborator  |
|---|---|
|1. Store the QRCode and its QRCodeLocation in key-value pairs|QRCode|
|2. Give out a sorted array of QRCode from nearest to fastest and prune the array at certain point |QRCodeLocation|


# Class: Maps
| Responsibility | Collaborator |
|---|---|
|1. Present the map on in the fragment|Player|
|2. Show each player on the map on its precise geolocation|MapsActivity|
|3. Init Maps and callback|QRCodeLocationSeries|
|4. Allow Player to click on an user on the map and see their info||


# Class: MapsActivity
| Responsibility | Collaborator |
|---|---|
|1. Allow Player to manipulate the map|Maps|
|2. Concentrate and zoom in on the current location|Player|
|3. Allow Player to zoom in and zoom out on the map||


# Class: Camera
| Responsibility | Collaborator |
|---|---|
|1. Apply for camera usage permission.|StoreLocal|
|2. Allow user to take a picture of their code|QRCode|


# Class: CameraActivity
| Responsibility | Collaborator |
|---|---|
|1. Allow Player to adjust the picture of QRCode just took|Camera|


# Class: WelcomeFragment
| Responsibility | Collaborator |
|---|---|
|1. Display and inflate the welcome view. | Authenticate |
|2. Show the sign-up fragment if it's the first time logging in. | SignUpFragment |


# Class: SignUpFragment
| Responsibility | Collaborator |
|---|---|
|1. Provide input field for the player to sign up as a user. | WelcomeFragment |
|2. Call hash generator to generate sensitive information about the user into hash code. | HashGenerator |
|3. Call LocalStore to store the hash code locally. | LocalStore |


# Class: HomeFragment
| Responsibility | Collaborator |
|---|---|
|1. Show the homepage of the app. | QRCode |
|2. Give the user options to view the QRCodes. | WelcomeFragment |


# Class: ViewQRCodeFragment
| Responsibility | Collaborator |
|---|---|
|1. Show the QRCodes and their info. | QRCodeDBActivity |
|2. Allow editing and deletion of the QRCodes. | QRCode |
|3. Allow | VisualRep |


# Class: ContactFragment
| Responsibility | Collaborator |
|---|---|
|1. Fetch the friends of this player. | PlayerDBActivity |
|2. Allow users to see each friend's profile. | Player |
|3. Fetch the QRCodes by other friends. ||


# Class: SearchFragment
| Responsibility | Collaborator |
|---|---|
|1. Allow user to search by QRCode | Player |
|2. Allow user to search for player | QRCode |
|| QRCodeSeries |


# Class: ProfileFragment
| Responsibility | Collaborator |
|---|---|
|1. Show the information of the player. | Player |
||ContactFragment|


# Class: HighScorePage
| Responsibility | Collaborator |
|---|---|
|1. Show the highest score ranking of all players. | QRCodeSeries |
|2. Allow user to select and see highest score of all friends. | Player |


# Class: MapFragment
| Responsibility | Collaborator |
|---|---|
|1. Show the map and show the nearby users on the map. | Map |
|2. Allow player to click on the nearby user and see their score and profile. | QRCode |
|| QRCodeSeries |


# Class: QRCodeCollectionFragment
| Responsibility | Collaborator |
|---|---|
|1. Show the collection of QRCodes | QRCode |
|2. Allow user to see the details of each QRCode ||