# Class: QRCode
| Responsibility  | Collaborator  |
|---|---|
|1.Store the Username associated with this QRCode   |QRCodeSeries    |
|2.Create and store the name of this QRCode   |QRCodeComments    |
|3.Calculate and store the score of this QRCode   |PlayerInfo    |
|4.Assign and store the id of the image associated with this QRCode instance  | QRCodeActivity   |
|5.Store the geolocation of this QRCode   | QRCodeLocation   |
|   |QRCodeLocationSeries   |



# Class: QRCodeSeries
| Responsibility  | Collaborator  |
|---|---|
|1.Add a new QRCode to the series  |QRCode|
|2.Retrieve the info of a QRCode from the series  ||
|3.Remove a QRCode from the series   ||
|4.Sort the QRCodes in the series by their score  |    |
|5.Calculate and store the sum of all the score in the series  | |
|6.Search for the QRCode info by username as input   ||

# Class: QRCodeComments
| Responsibility  | Collaborator  |
|---|---|
|1.Store the imageId being commented and the comment string in key-value pairs |QRCode|
|2.Search and retrieve all comments with same imageId ||

# Class: LocalStore
| Responsibility  | Collaborator  |
|---|---|
|1.Generate a token and store it locally. |PlayerInfo |
|2.Store the images locally with their id. |QRCodeActivity|


# Class: PlayerInfo
| Responsibility  | Collaborator  |
|---|---|
|1.Check if this is the first time this user log in. |QRCode|
|2.Provide sign up page if the player is logging in this app for the first time. |PlayerInfoActivity|
|3.Access and check the token stored locally on the phone and compare with the token in the database.   ||
|4.Store the username of this player |    |
|5.Store the contact info for this player  | |
|6.Retrieve the player’s username and its contact info   ||


# Class: PlayerInfoActivity
| Responsibility  | Collaborator  |
|---|---|
|1.Fetch Playerinfo from the database |PlayerInfo|
|2.Store Playerinfo into the database ||


# Class: QRCodeActivity
| Responsibility  | Collaborator  |
|---|---|
|1.Store the image id of the QRCode |QRCode |
|2.Upload the info of the QRCode pics stored locally on the phone to the database (But not the image itself) |QRCodeSeries|
|3.Scan the QRCode and upload the info of the QRCode to the database  ||
|4.Store the username of this player |    |
|5.Present the QRCode and its info in the fragment  | |
|6.Dismiss one QRCode   ||

# Class: PlayerInfoActivity
| Responsibility  | Collaborator  |
|---|---|
|1.Store the username of the QRCode|QRCode|
|2.Store the geolocation of the QRCode ||


# Class: QRCodeLocationSeries
| Responsibility  | Collaborator  |
|---|---|
|1.Store the QRCode and its QRCodeLocation in key-value pairs|QRCode|
|2.Give out a sorted array of QRCode from nearest to fastest and prune the array at certain point |QRCodeLocation|




