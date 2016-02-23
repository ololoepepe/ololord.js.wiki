ololord.js uses `IPInfoDB` database for geolocation. You have to download the appropriate DB file (in CSV format) yourself and convert it into SQLite 3 database using the `tools/geolocation.js` script. The `.csv` file may be downloaded [here](http://lite.ip2location.com/database-ip-country-region-city) (registration is required). After downloading the file, run:

```
./tools/geolocation.js <path/to/file.csv>
```

**Note:** The operation may take some time (up to 10-20 minutes, depending on your hardware).