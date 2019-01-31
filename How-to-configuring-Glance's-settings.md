**This is an early beta version meant for Glance version 2.2 beta-testers. This is not relevant if running the public version 2.1.currently**

## How to configuring Glance's settings
- Requirements: 
  - Glance watch face receiving blood sugars from your data source ([Setting up your data source](https://github.com/Rytiggy/Glance/wiki/How-to-set-up-Glance))
## Steps
### Settings glossary / key
   - <a name="datasource">**Data Source:**</a> Where your blood sugars are being hosted in the cloud.
      - Dexcom
         - Username: Your dexcom username
         - Password: your dexcom password
         - International: Toggle to switch between international (not in USA) share server and national share server
      - Nightscout
         - Site name: Nighscout app name or nightscout URL both will work in 2.2
           - Acceptable formates 
              - https://AppName.herokuapp.com
              - AppName
         - Nightscout host site: Where you're nightscout site is hosted at. Heroku or Azure.
      - xDrip+
      - Spike
      - Custom
        - a custom api URL with data formatted similar to nightscout 
   
## Troubleshooting 