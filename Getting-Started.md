



To use the chayns® Backend API, you have to register your Tapp in the Tapp Administration in the [TSPN](https://en.tspn.tobit.software/).<br>
With the registration, you will get a Tapp Secret. This secret is very important and you shouldn't use your secret in your frontend!

All API calls will be verified by the Tapp Secret along with the TappID, or by a PageAccessToken. If you want to send the backend API requests from the frontend, you have to use a PageAccessToken. See the [Getting Started](https://github.com/TobitSoftware/chayns-backend/wiki/Getting-Started) for more information.
