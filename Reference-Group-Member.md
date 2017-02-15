### Table of Contents
* [Get all UAC Members](#getAll)
* [Get UAC Member](#get)
* [Add User to UAC Group](#add)
* [Delete User from UAC Group](#delete)


***

### <a name="getAll">Get all UAC Members</a>
This method will get information about all members of an UAC group. It returns one object for each member.

```
GET https://api.chayns.net/v2.0/{LocationID}/UAC/{GroupID}/User?[filter=value]
```

**Permissions**<br>
'PublicInfo', 'UserInfo', 'SeeUAC'

**Header**<br>
Authorization: Basic {TappId}:{Secret}

The part 'TappID:Secret' has to be Base64 encoded.

**Parameter**
* LocationID : int - Can be found in chayns.env.site.
* TappID : int - Can be found in chayns.env.site.tapp.
* GroupID : int - Can be found in chayns.env.

**Filter**<br>
FirstName, LastName, Name, Gender

**Result**
* firstName : string - The first name of the current user.
* lastName : string - The last name.
* name : string - The full name of the user.
* picture : string - The url to the users facebook profile picture.
* gender : string - The gender of the current user.
* userId : int - The userId.
* personId : string - The users personId.

***

### <a name="get">Get UAC Member</a>
This method will get information about a specific member of an UAC group.

```
GET https://api.chayns.net/v2.0/{LocationID}/UAC/{GroupID}/User/{UserID}
```

**Snippet**
* [Check if an user is in an specified UAC group](https://github.com/TobitSoftware/chayns-snippets/tree/master/Backend/CheckForUACGroup)

**Permissions**<br>
'PublicInfo', 'UserInfo', 'SeeUAC'

**Header**<br>
Authorization: Basic {TappId}:{Secret}

The part 'TappID:Secret' has to be Base64 encoded.

**Parameter**
* LocationID : int - Can be found in chayns.env.site.
* TappID : int - Can be found in chayns.env.site.tapp.
* GroupID : int - Can be found in chayns.env.
* UserID : int - Can be found in chayns.env.user.

**Result**
* firstName : string - The first name of the current user.
* lastName : string - The last name.
* name : string - The full name of the user.
* picture : string - The url to the users facebook profile picture.
* gender : string - The gender of the current user.
* userId : int - The userId.
* personId : string - The users personId.

***

### <a name="add">Add User to UAC Group</a>
This method adds a user to a specific Tapp-UAC group. It returns information about the added user.

_Tapp UAC groups are based on the installed Developer Tapp. If the Tapp is deleted, the UAC group will be removed automaticly._

```
POST https://api.chayns.net/v2.0/{LocationID}/UAC/{GroupID}/User/{UserID}
```

**Snippet**
* [Add an user to an UAC group](https://github.com/TobitSoftware/chayns-snippets/tree/master/Backend/AddUserToUacGroup)

**Permissions**<br>
'PublicInfo', 'UserInfo', 'SeeUAC', 'EditUAC'

**Header**<br>
Authorization: Basic {TappId}:{Secret}

The part 'TappID:Secret' has to be Base64 encoded.

**Parameter**
* LocationID : int - Can be found in chayns.env.site.
* TappID : int - Can be found in chayns.env.site.tapp.
* GroupID : int - Can be found in chayns.env.
* UserID : int - Can be found in chayns.env.user.

**Result**
* firstName : string - The first name of the current user.
* lastName : string - The last name.
* name : string - The full name of the user.
* picture : string - The url to the users facebook profile picture.
* gender : string - The gender of the current user.
* userId : int - The userId.
* personId : string - The users personId.

***

### <a name="delete">Delete User from UAC Group</a>
This method removes a User from a Tapp-UAC group.

_Tapp UAC groups are based on the installed Developer Tapp. If the Tapp is deleted, the UAC group will be removed automaticly._

```
DELTE https://api.chayns.net/v2.0/{LocationID}/UAC/{GroupID}/User/{UserID}
```

**Permissions**<br>
'PublicInfo', 'UserInfo', 'SeeUAC', 'EditUAC'

**Header**<br>
Authorization: Basic {TappId}:{Secret}

The part 'TappID:Secret' has to be Base64 encoded.

**Parameter**
* LocationID : int - Can be found in chayns.env.site.
* TappID : int - Can be found in chayns.env.site.tapp.
* GroupID : int - Can be found in chayns.env.
* UserID : int - Can be found in chayns.env.user.