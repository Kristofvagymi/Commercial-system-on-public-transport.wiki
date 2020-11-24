Description of models in the system

* Advertisement
    * Id: integer
    * Countries: [ String ]
    * From: Time
    * To: Time
    * PicturePaths: [ String ]
    * Valid: Boolean
    * MaxAppearance: integer
    * AppearanceLeft: integer
    * StartOfMonth: Date
* User
    * Username: String
    * Password: String
    * Role: enum of [ transport_admin, commercial_admin, advertiser ]
    * Money: integer
    * Blockable: Boolean
* Vehicle
    * RegistrationNumber: String
    * Countries: [String]
* AdminAdvertisement
    * RegistrationNumber: String
    * PathsToPictures: [String]
    * From: Time
    * To: Time


