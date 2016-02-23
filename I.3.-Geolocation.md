ololord.js uses `IPInfoDB` database for geolocation. You have to download the appropriate DB file (in CSV format) yourself and convert it into SQLite 3 database using the `tools/geolocation.js` script. The `.csv` file may be downloaded [here](http://lite.ip2location.com/database-ip-country-region-city) (registration is required). If you use IPv6, you should download an IPv6 version of `IPInfoDB` database, otherwise IPv4 version should be used.

After downloading the file, run:

```
./tools/geolocation.js <path/to/file.csv>
```

**Note:** The operation may take some time (up to 10-20 minutes, depending on your hardware).

**Note2:** Geolocation is really fast (~5 milliseconds per query).