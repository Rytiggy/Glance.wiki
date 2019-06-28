### Troubleshooting 
#### Common error codes
- DSE: Data Source error (Generic error with [data source](https://github.com/Rytiggy/Glance/wiki/How-to-configuring-Glance's-settings#datasource) try opening Glance's settings) 
- E500: A very general HTTP status code that means something has gone wrong on your site's server but the server could not be more specific on what the exact problem is.
- E503: A HTTP status code that means the server is simply not available right now. Or you haven't configured your data source right.
- E504: Gateway Timeout
- E404: Could not locate your data source
#### Sync Issues? 
- The Fitbit app must be running to get readings on the watch 
- Restart everything
   1. Try restarting the watch by holding the power button and the lower right button for 15 seconds 
   2. Try restarting your phone
   3. Then open the fitbit app and click on the sync button
- Try to follow the steps listed in [this help article](https://thedroidguy.com/2018/12/fitbit-versa-syncing-issue-connection-with-android-device-keeps-dropping-1095665). It should help you get your watch to update correctly.
##### iPhone only
- One thing to make sure is that you have Background App Refresh turned on for the Fitbit app and the spike app/ Dexcom app.
The iPhone will put to sleep those app when they are not open causing it to not receive blood sugars. Disable this in settings > general > Background app refresh then scroll through the list of apps and disable it for Dexcom or Spike (depending on your data source) and Fitbit apps
