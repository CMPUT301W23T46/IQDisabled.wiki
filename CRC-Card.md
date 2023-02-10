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