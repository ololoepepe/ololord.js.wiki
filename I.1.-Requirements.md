# Hardware

* 2 GHz CPU is recommended. Though there is no actual limit, file processing may be annoyingly slow if your CPU is slow.
* 1-1.5 GB of free RAM. Technically, 200-300 MB should be enough, but due to a strange Node.js or Express bug memory consumption sometimes increases up to 700-800 MB for some 0.5-1 seconds and then decreases back to normal value.

# OS

Linux x32/x64. Any UNIX-like system will be OK (in theory). Tested on Centos 7.1 x64.

# Node.js

Node.js 5.0.0+. 4.2.x may be OK, but this is not tested.

# Libraries and tools

* sqlite3 (including the dev libs).
* Cairo (for the ```canvas``` package). Please, refer to [npmjs](https://www.npmjs.com/package/canvas#installation).
* ImageMagick.
* file (should support video/webm MIME-type).
* ffmpeg (with support of mp3, ogg, webm and png). Please, refer to [this article](http://habrahabr.ru/post/132495/) for example of how to build ffmpeg with all required formats support (don't be confused by the language, just execute the commands). [Another one](https://trac.ffmpeg.org/wiki/CompilationGuide/Centos) (in English).