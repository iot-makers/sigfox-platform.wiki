- Open app and register:

![login](https://github.com/luisomoreau/sigfox-platform/blob/master/doc/img/login.png)

![register](https://github.com/luisomoreau/sigfox-platform/blob/master/doc/img/register.png)

![login-2](https://github.com/luisomoreau/sigfox-platform/blob/master/doc/img/login-2.png)

Note that, the first user to register will be granted an admin role.
The other users to register will be granted user roles.

When you logged in successfully, you will arrive on the overview page. At this stage, it should be empty:

![overview](https://github.com/luisomoreau/sigfox-platform/blob/master/doc/img/overview-empty.png)

Now want to create a callback from the Sigfox Backend to push incoming messages to the platform:

Navigate to the Connectors tab and create a developer access token:

![create-access-token](https://github.com/luisomoreau/sigfox-platform/blob/master/doc/img/create-dev-access-token.png)

Now go to the Sigfox Backend and click on the INFORMATION tab of your device:

![device-info](https://github.com/luisomoreau/sigfox-platform/blob/master/doc/img/backend-device-info.png)

Click on the CALLBACKS tab:

![create-callback](https://github.com/luisomoreau/sigfox-platform/blob/master/doc/img/backend-view-callbacks.png)

Create a new callback:

![new-callback](https://github.com/luisomoreau/sigfox-platform/blob/master/doc/img/new-callback.png)

Copy past the information provided in the platform:

![uplink-callback](https://github.com/luisomoreau/sigfox-platform/blob/master/doc/img/connector-create-uplink-callback.png)

![backend-uplink-callback](https://github.com/luisomoreau/sigfox-platform/blob/master/doc/img/uplink-callback.png)

Do the same for the Geolocation callback:

![geoloc-callback](https://github.com/luisomoreau/sigfox-platform/blob/master/doc/img/connector-create-geoloc-callback.png)

![backend-geoloc-callback](https://github.com/luisomoreau/sigfox-platform/blob/master/doc/img/geoloc-callback.png)

Send a Sigfox message again with your device and view it on the platform:

![overview-first-message](https://github.com/luisomoreau/sigfox-platform/blob/master/doc/img/overview-first-message.png)

The Geolocation information may take up to 10 seconds to arrive. This is the necessary time for all the messages to be received by Sigfox Backend and to process the Geolocation service.