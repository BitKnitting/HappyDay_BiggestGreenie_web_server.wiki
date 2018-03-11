We found [this video](https://youtu.be/AtEqbYTLHfs?t=147) to be useful if you are not familiar with systemd.  
```  
pi@greenie:~ $ systemctl list-units | grep biggest
biggestgreenie_flask.service                                                 loaded active running   The Biggest FLASK Greenie Service                                                        
biggestgreenie_pagekite.service                                                                 loaded active running   The Biggest Greenie PAGEKITE Service 
```
* [biggestgreenie_flask.service](https://github.com/BitKnitting/HappyDay_BiggestGreenie_web_server/blob/master/systemd%20files/biggestgreenie_flask.service) 
* [biggestgreenie_pagekite.service](https://github.com/BitKnitting/HappyDay_BiggestGreenie_web_server/blob/master/systemd%20files/biggestgreenie_pagekite.service)
