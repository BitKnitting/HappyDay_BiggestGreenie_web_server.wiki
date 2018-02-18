<img src="https://docs.google.com/drawings/d/e/2PACX-1vST_uNR9ul9XAUtcEKxmo492bNLSOzwIhtH9lSPAPwUsy6COaro86cO-RT-qrLdb1nK2N2RgJ6wOX16/pub?w=395&amp;h=241">

# What
The EnergyMonitor.db file stores the energy readings.  It is created using the peewee ORM models defined in [EnergyReadingModel.py](https://github.com/BitKnitting/HappyDay_BiggestGreenie_web_server/blob/master/EnergyReadingModel.py).  Readings come in from the Energy Monitor sensors via mqtt messages that are brokered by a Mosquitto service running on the Raspberry Pi.  
## AJAX
We used the jQuery AJAX method to get data to the web client. The code is in readings.html: 
```
     theURL = "https://happyday.pagekite.me/getData"
      //theURL = "http://greenie:5000/getData"
      var settings = {
        "async": true,
        "crossDomain": true,
        "url": theURL,
        "method": "POST",
        "headers": {
          "Content-Type": "application/json",
        },
        "processData": false,
        "data": inputVars
      }
      // Get the data
      $.ajax(settings).done(function(response) {
        // TBD: If there is no data, a -1 is returned for response.
        // That means there is nothing to plot.  The graph area should
        // have something like the text "no data available"
          plotReadings(response);
      });
```
We haven't used Ajax before. [The Postman tool](https://www.getpostman.com/) is a very sweet way to understand and debug ajax <-> Flask interactions.  The JQuery settings variable is discussed [here](http://api.jquery.com/jquery.ajax/#jQuery-ajax-settings).

##FLASK
The request is routed to the /readings route by Flask.  The Flask app file is [BiggestGreenie.py](https://github.com/BitKnitting/HappyDay_BiggestGreenie_web_server/blob/master/BiggestGreenie.py).

### Yuckiness
There's got to be a better way than hard coding the path to the database.  The challenge is EnergyMonitor.db is opened by systemctl on the Raspberry Pi.  We didn't know a "better way" than using an absolute path, ie:
` database = peewee.SqliteDatabase("/home/pi/web_server/EnergyMonitor.db") `

