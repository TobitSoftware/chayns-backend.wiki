### Table of Contents
* [Get all UAC Groups](#getAll)
* [Get UAC Group](#get)
* [Create UAC Group](#create)
* [Modify UAC Group](#modify)
* [Delete  UAC Group](#delete)


***

### <a name="getAll">Get all UAC Groups</a>
This method will get information about all UAC groups of the site. It returns one object for each group.

```
GET https://api.chayns.net/v2.0/{LocationID}/UAC?[filter=value]
```

**Permissions**<br>
'PublicInfo', 'UserInfo', 'SeeUAC'

**Header**<br>
Authorization: Basic {TappId}:{Secret}

The part 'TappID:Secret' has to be Base64 encoded.

**Parameter**
* LocationID : int - Can be found in chayns.env.site.
* TappID : int - Can be found in chayns.env.site.tapp

**Filter**<br>
Name, ShowName, TappId

**Result**
* name : string - The internal name of the UAC group.
* showName : string - The public name of the UAC group.
* userGroupId : int - The identifier of the UAC group.
* countMember : int - A count of the group members.

***

### <a name="get">Get UAC Group</a>
This method will get information about a specific UAC group.

```
GET https://api.chayns.net/v2.0/{LocationID}/UAC/{GroupID}
```

**Permissions**<br>
'PublicInfo', 'UserInfo', 'SeeUAC'

**Header**<br>
Authorization: Basic {TappId}:{Secret}

The part 'TappID:Secret' has to be Base64 encoded.

**Parameter**
* LocationID : int - Can be found in chayns.env.site.
* TappID : int - Can be found in chayns.env.site.tapp
* GroupID : int - Can be found in chayns.env or using the request above.

**Result**
* name : string - The internal name of the UAC group.
* showName : string - The public name of the UAC group.
* tappId : int - The id of the tapp the groups belongs to.
* userGroupId : int - The identifier of the UAC group.
* countMember : int - A count of the group members.

***

### <a name="create">Create UAC Group</a>
This method allows you to create a Tapp-UAC group.

_Tapp UAC groups are based on the installed Developer Tapp. If the Tapp is deleted, the UAC group will be removed automaticly._

```
POST https://api.chayns.net/v2.0/{LocationID}/UAC
```

**Snippet**
* [Create an UAC group](https://github.com/TobitSoftware/chayns-snippets/tree/master/Backend/CreateUACGroup)

**Permissions**<br>
'PublicInfo', 'EditUAC'

**Header**<br>
Authorization: Basic {TappId}:{Secret}

The part 'TappID:Secret' has to be Base64 encoded.

**Body**
* showname : string - The public name of the group.
* name : string - The internal name of the group.

**Parameter**
* LocationID : int - Can be found in chayns.env.site.
* TappID : int - Can be found in chayns.env.site.tapp.

**Result**
* name : string - The internal name of the created group.
* showName : string - The public name of the created group.
* userGroupId : int - The identifier of the created group.
* tappId : int - The id of the tapp the group belongs to.
* countMember : int - A counter for all members of the created group. Obviously the value is 0 at this point.

***

### <a name="modify">Modify UAC Group</a>
This method allows you to modify the name and app name of a Tapp-UAC group.

_Tapp UAC groups are based on the installed Developer Tapp. If the Tapp is deleted, the UAC group will be removed automaticly._

```
PATCH https://api.chayns.net/v2.0/{LocationID}/UAC/{GroupID}
```

**Permissions**<br>
'PublicInfo', 'SeeUAC', 'EditUAC'

**Header**<br>
Authorization: Basic {TappId}:{Secret}

The part 'TappID:Secret' has to be Base64 encoded.

**Body**
* showname : string - The public name of the group.
* name : string - The internal name of the group.

**Parameter**
* LocationID : int - Can be found in chayns.env.site.
* TappID : int - Can be found in chayns.env.site.tapp.
* GroupID : int - Can be found using chayns.env or using the request above for getting all groups.

**Result**
* name : string - The internal name of the created group.
* showName : string - The public name of the created group.
* userGroupId : int - The identifier of the created group.
* tappId : int - The id of the tapp the group belongs to.
* countMember : int - A counter for all members of the created group. Obviously the value is 0 at this point.

***

### <a name="delete">Delete UAC Group</a>
This method deletes a Tapp-UAC group.

_Tapp UAC groups are based on the installed Developer Tapp. If the Tapp is deleted, the UAC group will be removed automaticly._

```
DELETE https://api.chayns.net/v2.0/{LocationID}/UAC/{GroupID}
```

**Permissions**<br>
'PublicInfo', 'SeeUAC', 'EditUAC'

**Header**<br>
Authorization: Basic {TappId}:{Secret}

The part 'TappID:Secret' has to be Base64 encoded.

**Parameter**
* LocationID : int - Can be found in chayns.env.site.
* TappID : int - Can be found in chayns.env.site.tapp.
* GroupID : int - Can be found using chayns.env or using the request above for getting all groups.
* ForceRemoveUacGroup : boolean - The group will be deleted only if it has no members or if this parameter is true.