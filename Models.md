Description of models in the system

* Advertisement
    * Id: integer
    * Title: String
    * Countries: [ String ]
    * From: Time
    * To: Time
    * fileName: String
    * path: String
    * MaxAppearance: integer
    * AppearanceLeft: integer
    * createdBy: ObjectId
    * lastPayed: Date
    * isSubsctiption: Boolean
* User
    * Username: String
    * Password: String
    * Role: enum of [ transport_admin, commercial_admin, advertiser, service ]
    * Money: integer
    * Blockable: Boolean
    * Blocked: Boolean
    * Tokens [String]
* Vehicle
    * RegistrationNumber: String
    * Countries: [String]
* AdminAdvertisement
    * RegistrationNumbers: [String]
    * FileName: String
    * Path: String
    * From: Time
    * To: Time


