# `file` utility

The `file` utility may output wrong MIME type for some `mp3` files.

The explanation and solution are given on [StackOverflow](http://superuser.com/questions/239846/file-i-returns-wrong-mime-type-for-an-mp3-with-integrated-image-thumbnail). Alternatively, you may build `file` from source, appending the following to the `magic/Header` file:

```
# MPEG Layer 3 audio files
0       short   &0xffe0     audio/mpeg
!:mime  audio/mpeg
# MPE with ID3 tag
0       string      ID3     audio/mpeg
!:mime  audio/mpeg
```