### Parameters

The different endpoints of the chayns Backend API often use the same parameters. Here is an overview of the basic parameters that every user of the API should know.

**LocationID**<br>
The ID of the current location. Can be found in the chayns.env.site object.

**TappID**<br>
The ID of the current tapp. Can be found in the chayns.env.site.tapp object.

**UserID**<br>
The ID of the user, that is currently logged in. Can be found in the chayns.env.user object.

**GroupID**<br>
The ID of a UAC group. It can be found in the chayns.env.site.tapp.userGroupIds object or in the chayns.env.user.groups object.

**DeviceID** (apps only)<br>
UID of the users device. Can be found in the chayns.env.device object. 

***

### Fields and Filters
Fields and filters are helpful to precise the request and to limit the returned data to the data you really need.

**Fields**<br>
Use fields to get just the information you need. Append them as url parameters, the values are comma-separated.<br>
**https://api.chayns.net/v2.0/{LocationID}/User?fields=firstName,lastName**<br>
This will return the name of each user of the given location. The fields are named exactly the same as the results of each request.

**Filters**<br>
Your request will return only the results matching your filter. Append them as url parameters.<br>
**https://api.chayns.net/v2.0/{LocationID}/User?gender=female**<br>
This will return all female users of the given location.