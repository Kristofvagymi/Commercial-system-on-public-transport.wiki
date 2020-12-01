# Description of models in database :floppy_disk:

## User :godmode: 
Represents user objects in the system. One user is given with _transport_admin_ role which represent user of the public transportation company. And an user is given with _commercial_admin_ role which represents employee of commercial organiser company. The most common role is advertiser who can create ads and upload money. Service role represent vehicles. Vehicles can download and broadcast ads.
* Username: String
     * Username of the user.
* Password: String
     * Password of the user.
* Role: enum of [ transport_admin, commercial_admin, advertiser, service ]
     * Role of the user.
* Money: integer
     * Currently uploaded money of the user.
* Blockable: Boolean
     * Is the user blockable.
* Blocked: Boolean
     * Is the user currenly blocked.
* Tokens [String]
         * Tokens used for authentication.

***

## Vehicle :bus:
Object representing vehicle objects. Registration number can be understood like _route number_ which identifies a bus route. Routes has fixed country list.
* RegistrationNumber: String
     * Unique registration number of the vehicle.
* Countries: [String]
     * Countries where the vehicle is present.

***

## Advertisement :moneybag:
This object represents an advertisement. Can be created by users with advertiser role. The advertisement image is stored on the file system, and the path to the image is stored in the db record. Favored countries and time zones can be set to the ad. If the _isSubsctiption_ variable is set to *true* the ad refreshes every month if the ad creator has enough money.
* Id: integer
     * Unique identifier
* Title: String
     * Title of the advertisement
* Countries: [ String ]
     * Favored country to show the ad.
* From: Time
     * Start of favored time to show the ad.
* To: Time
     * End of favored time to show the ad.
* fileName: String
     * Name of the file on the disk.
* path: String
     * Path to the file on the disk.
* MaxAppearance: integer
     * Max appearences of the advertisement.
* AppearanceLeft: integer
     * Currently how many appearences left.
* createdBy: ObjectId
     * Who created the advertisement.
* lastPayed: Date
     * If this ad is in subscription when was payed last time.
* isSubsctiption: Boolean
     * This is subscription or not.

***

## AdminAdvertisement :crown: :moneybag:
Admin advertisements are adverisements, which are created by admin users and can override normal advertisements.
If an admin advertisement is defined to a registration number it overrides normal ads.
* RegistrationNumbers: [String]
     * Registration numbers of selected vehicles.
* FileName: String
     * Name of the file on the disk.
* Path: String
     * Path to the file on the disk.
* From: Time
     * Start of favored time to show the ad.
* To: Time
     * End of favored time to show the ad.

## Payment :dollar:
Payment collection represents payments happened in the system. It is necessarily to save to make administration and invoicing easier.
* createdBy: [ObjectId]
     * ObjectId of the user who bought the ad.
* username: String
     * Username of the client.
* amount: Number
     * How much money spent.
* timeStamp: Date
     * Timestamp of the payments
* Title: String
     * Title of the paid advertisement