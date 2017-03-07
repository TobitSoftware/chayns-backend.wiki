So you have successfully registered your tapp in the developer administration?<br>
You may have noticed the 'permissions' accordion while configuring the tapp.

These permissions are fundamental to the chayns Backend API, since they are required in every request to the API (the required permissions for each request are listed in the specific reference. In the tapp administration just select all the permissions you need).<br>
The current available permissions are
* PublicInfo
* UserInfo
* SeeUAC
* EditUAC
* DeviceInfo
* Push 
* Intercom
* Mail

The requests in frontend and backend have the same structure. For the authorization you can use the Tapp Secret along with the TappID in the backend or a PageAccessToken in the frontend. (Take a look at [Authorization](https://github.com/TobitSoftware/chayns-backend/wiki/Authorization) )

The request structure looks like
```
https://api.chayns.net/{APIVersion}/{LocationID}/{Controller}/{ObjectID} 
```

(the ObjectID parameter is optional).
