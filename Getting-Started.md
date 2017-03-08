This is a Step-By-Step Getting Started, that will help you setting up your first running projects using chayns® and the chayns® Backend API.

### Requirements
* chayns® site (free)
* chayns® partner account (tspn)
* webserver (local-)
* Microsoft Visual Studio / NodeJS

### Step 1 - Clone the project
Clone or download the project from this [repository](https://github.com/TobitSoftware/chayns-backend/).<br>
Now choose a programming language for the backend (C# or NodeJS).<br>
Make sure that the backend project and the index.html file located in the 'GetLocationInfo' folder can be reached through the WWW.<br>
Follow the setup instructions for one of the backend projects and make the fetch-method in the index.html file pointing to your backend.

### Step 2 - Register a developer tapp
Go to the tapp administration and register a new tapp. Call it whatever you want, but in the url field, point at the index.html mentioned in the last step.<br>
Select the required permission PublicInfo (The required permissions are listed for each api endpoint in the reference).<br> 
Note the tapp secret and installation code.<br>
The secret is required for authorization later on, the installation code is used to install this developer tapp on any chayns site.

### Step 3 - Install the tapp
On your chayns site, go to the configuration -> Tapps -> Add Tapp -> External Content.<br>
Choose any name. Where it says to add an URL, just insert the installation code you copied from the tapp administration.<br>
Now you have to agree to the requested permissions of the tapp you set in the tapp administration. Go ahead an the tapp is installed.<br>
Now go to the tapp and you will see a little intro text.

### Step 4 - Tapp Secret
If you open the console while on the tapp, there is an error log caused by a 409-http error.<br>
This is caused by the API because there is no tapp secret stored in the code.<br>
Now open the project you selected and add the tapp secret of your developer tapp.
* C#: Go to Controllers -> LocationController.cs and insert the tapp secret into the 'Secret'-variable
  * -> Rebuild the project
* NodeJS: Go to Src -> index.js and insert the tapp secret into the 'Secret'-variable
  * -> Execute 'npm run server' via the NodeJS command line while in the NodeJS directory (if the server is running already, it refreshs itself)

### Step 5 - Try it out
Now you can open the tapp on your chayns site and you can see the location info plotted in a content__card element.<br>
The information shown are the name of your chayns site, its siteId, locationId and the count of registered users.

***

### Conclusion
tba