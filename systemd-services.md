* We found [this video](https://youtu.be/AtEqbYTLHfs?t=147) to be useful if you are not familiar with systemd.  
* [Article on how to autorun service using systemd](https://www.raspberrypi-spy.co.uk/2015/10/how-to-autorun-a-python-script-on-boot-using-systemd/)
```  
pi@greenie:~ $ systemctl list-units | grep biggest
biggestgreenie_flask.service                                                 loaded active running   The Biggest FLASK Greenie Service                                                        
biggestgreenie_pagekite.service                                                                 loaded active running   The Biggest Greenie PAGEKITE Service 
```
* [biggestgreenie_flask.service](https://github.com/BitKnitting/HappyDay_BiggestGreenie_web_server/blob/master/systemd%20files/biggestgreenie_flask.service) 
* [biggestgreenie_pagekite.service](https://github.com/BitKnitting/HappyDay_BiggestGreenie_web_server/blob/master/systemd%20files/biggestgreenie_pagekite.service)
