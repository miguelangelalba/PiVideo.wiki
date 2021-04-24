Raspberry

At the moment the raspberry is using the integrated h264 encoder with a fr=5 and a 1080p resolution.

Server

* Joining multiple videos :
It' s very important to note the -c Copy argument in this command. This parameter doesn't touch the original encoding, which improves the performance of joining the videos in a few seconds. This can be done in this way since the videos have been recorded with the same characteristics.

`ffmpeg -f concat -safe 0 -i video.txt -c copy final.mp4`