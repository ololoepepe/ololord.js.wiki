# Requirements

* 2 GHz CPU is recommended. Though there is no actual limit, file processing may be annoyingly slow if your CPU is slow.
* 1-1.5 GB of free RAM. Technically, 200-300 MB should be enough, but due to a strange Node.js or Express bug memory consumption sometimes increases up to 700-800 MB for some 0.5-1 seconds and then decreases back to normal value.
* Linux x32/x64. Any UNIX-like system will be OK (in theory). Tested on Centos 7.1 x64.
* Node.js 5.0.0+. 4.2.x may be OK, but this is not tested.
* sqlite3 (including the dev libs).
* ImageMagick.
* file (should support video/webm MIME-type).
* ffmpeg (with support of mp3, ogg, webm and png). Please, refer to [this article](http://habrahabr.ru/post/132495/) for example of how to build ffmpeg with all required formats support (don't be confused by the language, just execute the commands).

# Node.js packages

Listed in package.json. Just ```npm install``` them. OK, some tips.

## canvas

You will need to install Cairo. Refer to [npmjs](https://www.npmjs.com/package/canvas#installation).

## then-redis

First you have to install ```redis``` version 2.3.0 (and not higher). ```then-redis``` depends on ```redis``` version 0.12.1 for some reason, but that version works really slow. On the other hand, version 2.4.x is also not supported. May be I will fork ```then-redis``` later and fix that, but now just use ```npm install redis@2.3.0```. An error/warning message will be shown. Just ignore it.

# Patching

When a form is parsed with ```formidable```, multiple files with the same field name are parsed, but only one of them is finally available. So the saved file may not be deleted and pollutes temporary directory.

To fix this, apply the patch: ```cd patch && ./apply.sh```.

# Geolocation

ololord.js uses IPInfoDB database for geolocation. You have to download the appropriate DB file (in CSV format) yourself and convert it into SQLite 3 database using the script (```tools/geolocation.js```). The .csv file may be downloaded [here](http://lite.ip2location.com/database-ip-country-region-city) (registration is required). After downloading the file, run: ```tools/geolocation.js <path/to/file.csv>```.

If you use IPv6, you should download an IPv6 version of IPInfoDB database, otherwise IPv4 version should be used.

**Note:** Geolocation is really fast (~5 milliseconds per query).