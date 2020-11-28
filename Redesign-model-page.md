## User
Represents user objects in the system. One user is given with _transport_admin_ role which represent user of the public transportation company. 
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