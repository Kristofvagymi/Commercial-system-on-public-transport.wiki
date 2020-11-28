Description of models in the system

* Advertisement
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

* User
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

* Vehicle
    * RegistrationNumber: String
         * Unique registration number of the vehicle.
    * Countries: [String]
         * Countries where the vehicle is present.

***

* AdminAdvertisement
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