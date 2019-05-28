## How to configuring Glance's settings
- Requirements: 
  - Glance watch face receiving blood sugars from your data source ([Setting up your data source](https://github.com/Rytiggy/Glance/wiki/How-to-set-up-Glance))
### Steps
- Glance has a very dynamic set of settings allowing it to be used in a variety of different use cases. below are the settings that you can change to your liking.
#### Settings glossary / key
   - <a name="datasource">**Data Source:**</a> Where your blood sugars are being hosted in the cloud.
      - [Dexcom](https://github.com/Rytiggy/Glance/wiki/How-to-setup-Dexcom-as-a-data-source)
         - Username: Your dexcom username
         - Password: your dexcom password
         - International: Toggle to switch between international (not in USA) share server and national share server
      - [Nightscout](https://github.com/Rytiggy/Glance/wiki/How-to-setup-Nightscout-as-a-data-source)
         - Site name: Nighscout app name or nightscout URL both will work in 2.2
           - Acceptable formates 
              - https://SiteName.herokuapp.com
              - SiteName
         - Nightscout host site: Where you're nightscout site is hosted at. Heroku or Azure.
      - [xDrip+](https://github.com/Rytiggy/Glance/wiki/How-to-setup-xDrip--as-a-data-source)
      - [Spike](https://github.com/Rytiggy/Glance/wiki/How-to-setup-Spike-as-a-data-source)
      - Custom
        - a custom api URL with data formatted similar to nightscout 
   - <a name="glucoseunits">**Glucose Units:**</a> The unit type you are in `mgdl` or `mmol`
   - <a name="highthreshold">**High threshold:**</a> The limit when the high alert will fire
   - <a name="lowthreshold">**Low threshold:**</a> The limit when the low alert will fire
   - <a name="disablealerts">**Disable Alerts:**</a> Disable all alerts
   - <a name="extraglucosesettings">**Extra glucose settings:**</a> Advanced glucose settings handling settings that don't normally need changed 
   - <a name="highalerts">**High alerts:**</a> alert to high blood sugars when blood sugar is above high threshold
   - <a name="dismisshighfor">**Dismiss high alerts for n minutes:**</a> How long to dismiss the high alert for after user dismissal.
   - <a name="lowalerts">**Low alerts:**</a> alert to low blood sugars when blood sugar is below low threshold
   - <a name="dismisslowfor">**Dismiss low alerts for n minutes:**</a> How long to dismiss the low alert for after user dismissal.
   - <a name="rapidrise">**Rapid rise alerts:**</a> Alert to rapid rises in blood sugars (double up)
   - <a name="rapidrise">**Rapid fall alerts:**</a> Alert to rapid falls in blood sugars (double down)
   - <a name="loopstatus">**Loop status alerts:**</a> Alert when loop status is in warning state 
   - <a name="staledata">**Stale date alerts:**</a> Alert when data is more then 25 minutes old.
   - <a name="staleDataAlertAfter">**Stale data alerts after n minutes:**</a> How long to wait before alerting to stale data
   - <a name="dismisswhenbackinrange">**Dismiss alarm when back in range :**</a> If alert was fired in the last n minutes (based on users alert times) but blood sugar goes within thresholds during that time. allow another alert to be fired if threshold is met. 
   - <a name="timeformat">**Time format:**</a> A time format to display time in 24 or 12 hours
   - <a name="dateformat">**Date format:**</a> A date formate based on users preference 
   - <a name="dayOfWeek">**Day of week at end of date:**</a> Adds day of week to end of date 
   - <a name="maingraphpredictions">**Main Graph Predictions:**</a> Enable predictions on main graph (note this is only available if you have it enabled on your end points) 
   - <a name="largegraphpopup">**Large graph popup screen:**</a> Adds a more detailed large graph pop screen. to open and close the large graph tap the graph in the lower right hand corner
      - <img src="https://media.giphy.com/media/1WbRR9FSE6WhYxaPIP/giphy.gif" width="200px">

   - <a name="backgroundcolor">**Background color:**</a> Select a color for the watch background 
      - The white circle color is used for randomly generating a color. you can also enter [hex values](https://www.color-hex.com/) for any color.
          - **Hex Color One:** A hex color code that is used for the top background color on the watch
          - **Hex Color Two:** A hex color code that is used for the bottom background color on the watch
          - **Text Color:** A hex color code that is used for changing the text color on the watch



  - <a name="layouts">**Customize:**</a> The layouts are used to change the default values with other ones present from your data source.(currently only working for nightscout)

### Helpful resources
This video outlines how to setup Glance for various use cases: 
https://www.youtube.com/watch?v=3rNK4goaVUE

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


