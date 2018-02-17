<img src="https://docs.google.com/drawings/d/e/2PACX-1vST_uNR9ul9XAUtcEKxmo492bNLSOzwIhtH9lSPAPwUsy6COaro86cO-RT-qrLdb1nK2N2RgJ6wOX16/pub?w=395&amp;h=241">

# What
The EnergyMonitor.db files stores the energy readings.  It is created using the peewee ORM models defined in [EnergyReadingModel.py](https://github.com/BitKnitting/HappyDay_BiggestGreenie_web_server/blob/master/EnergyReadingModel.py).  Readings come in from the Energy Monitor sensors via mqtt messages that are brokered by a Mosquitto service running on the Raspberry Pi.

### Yuckiness
There's got to be a better way than hard coding the path to the database.  The challenge is EnergyMonitor.db is opened by systemctl on the Raspberry Pi.  We didn't know a "better way" than using an absolute path, ie:
` database = peewee.SqliteDatabase("/home/pi/web_server/EnergyMonitor.db") `

