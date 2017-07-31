# Using FFMPEG with Red5 Pro

 * [Introduction](#introduction)
 * [Understanding Red5 pro resources](#understanding-red5-pro-resources)
 * [Publishing s stream to Red5 pro](#publishing-stream-to-red5-pro)
   * [Publish from devices](#publish-from-devices)
   * [Publish from file](#publish-from-file)
 * [Reading a stream from Red5 pro](#reading-a-stream-from-red5-pro)
 * [Re-streaming using ffmpeg](#re-streaming-using-ffmpeg)
   * [Multi Bitrate streaming](#multi-bitrate-streaming)
   * [Re-Streaming to Youtube](#re-streaming-to-youtube)
 * [Miscellaneous examples](#miscellaneous-examples)
 * [Conclusion](#conclusion)


---

## Introduction


[Ffmpeg](https://ffmpeg.org/) is an open source audio/video processing software which is capable of grabbing, publishing, downloading and transcoding media streams in real-time and via post-processing.

Given its vast range of supported codecs, ffmpeg can be used as a encoder/decoder in conjunction with Red5 pro to work with media streams. [Ffmpeg](https://ffmpeg.org/) also popularly known as the swiss knife of streaming.

FFmpeg commands are command line based. They are generally executed from your shell/command prompt. Alternately you can also execute these commands from a  programming language API for executing command line processes.


__The basic format of a ffmpeg command:__

```
ffmpeg [input-flags] -i [input-source] [output-flags] [output-source]

```

[ Describe the command format here]



* FFmpeg for windows is available from [ffmpeg.zeranoe.com]( https://ffmpeg.zeranoe.com/builds/)

* Ffmpeg for linux should be compiled and built from source (to include all the latest codecs & libraries)) based on your operating system favour. It is recommended that you use either [Ubuntu](https://trac.ffmpeg.org/wiki/CompilationGuide/Ubuntu) or [CentOs](https://trac.ffmpeg.org/wiki/CompilationGuide/Centos) operating system for running Red5 pro friendly FFmpeg build. 


Once you have acquired the FFmpeg software, you can run the following test command at your shell prompt to see what codecs your FFmpeg build supports:

__Command__

```
ffmpeg -i
```


__Sample output__

```
ffmpeg version N-82597-gd316b21 Copyright (c) 2000-2016 the FFmpeg developers
  built with gcc 5.4.0 (GCC)
  configuration: --enable-gpl --enable-version3 --disable-w32threads --enable-dxva2 --enable-libmfx --enable-nvenc --enable-avisynth --enable-bzlib --enable-fontconfig --enable-frei0r --enable-gnutls --enable-iconv --enable-libass --enable-libbluray --enable-libbs2b --enable-libcaca --enable-libfreetype --enable-libgme --enable-libgsm --enable-libilbc --enable-libmodplug --enable-libmp3lame --enable-libopencore-amrnb --enable-libopencore-amrwb --enable-libopenh264 --enable-libopenjpeg --enable-libopus --enable-librtmp --enable-libschroedinger --enable-libsnappy --enable-libsoxr --enable-libspeex --enable-libtheora --enable-libtwolame --enable-libvidstab --enable-libvo-amrwbenc --enable-libvorbis --enable-libvpx --enable-libwavpack --enable-libwebp --enable-libx264 --enable-libx265 --enable-libxavs --enable-libxvid --enable-libzimg --enable-lzma --enable-decklink --enable-zlib
  libavutil      55. 40.100 / 55. 40.100
  libavcodec     57. 66.106 / 57. 66.106
  libavformat    57. 58.100 / 57. 58.100
  libavdevice    57.  2.100 / 57.  2.100
  libavfilter     6. 67.100 /  6. 67.100
  libswscale      4.  3.101 /  4.  3.101
  libswresample   2.  4.100 /  2.  4.100
  libpostproc    54.  2.100 / 54.  2.100
```



__References:__

* [Ffmpeg compilation guide](https://trac.ffmpeg.org/wiki/CompilationGuide)




## Understanding Red5 pro resources
---

Red5 pro resources are defined in the context of `scopes`. Scopes are virtual provisions (analogous to hard drive partitions) within which Red5 resources such as connections, streams etc reside. When you `connect` to Red5 pro, you basically connect to an application running on the red5 pro instance to publish/subscribe.


### The basic format of a Red5 pro connection url

```
protocol://server-host:port/application-name

```

* protocol: The Red5 pro supported protocol using which you wish to connect to the server for consuming services. Red5 pro supports RTMP, RTSP and HLS protocols in the context of FFmpeg streaming.

* server-host: The Red5 pro instance host (DNS/IP) address.

* port: The port over which the connection is to be established. Ports are based on supported protocols. For example, RTMP uses 1935, RTSP uses 8554 etc. For more information, you can check out [this article on supported Red5 pro ports](https://red5pro.zendesk.com/hc/en-us/articles/216704367quired-Ports). 

* application-name: The application is the connection point on the server where the client connects to. The application is a special type of `scope` (top level scope) where in all the resources are created. The most commonly used application in the Red5 pro server for streaming is the `live` application. The `live` app is distributed with every Red5 pro release.


> When attempting to publish or subscribe a stream on Red5 pro, we use the following format.

```
protocol://server-host:port/application-name/streamname
```

### Viewing a stream

To view a live stream which is running on Red5 pro, you can navigate to the subscribe page: `http://{host}:5080/live/subscribe.jsp?host={host}` and open the link to the listed stream that you wish to view in a new page.

If your stream is not listed on the subscribe page, then your stream is not being published to Red5 pro.



## Publishing stream to Red5 pro
---


### Publish from devices


FFmpeg allows publishing standard a/v devices to Red5 pro media server. A detailed article is published [on the FFmpeg trac site](https://trac.ffmpeg.org/wiki/Capture/Webcam), describing how to get a list of devices on your OS platform and using one of those devices to publish a stream to Red5 pro.


__Sample command to get list of devices (Windows)__
```
ffmpeg -list_devices true -f dshow -i dummy
```

__Sample output__

```
ffmpeg version N-82597-gd316b21 Copyright (c) 2000-2016 the FFmpeg developers
  built with gcc 5.4.0 (GCC)
  configuration: --enable-gpl --enable-version3 --disable-w32threads --enable-dxva2 --enable-libmfx --enable-nvenc --enable-avisynth --enable-bzlib --enable-fontconfig --enable-frei0r --enable-gnutls --enable-iconv --enable-libass --enable-libbluray --enable-libbs2b --enable-libcaca --enable-libfreetype --enable-libgme --enable-libgsm --enable-libilbc --enable-libmodplug --enable-libmp3lame --enable-libopencore-amrnb --enable-libopencore-amrwb --enable-libopenh264 --enable-libopenjpeg --enable-libopus --enable-librtmp --enable-libschroedinger --enable-libsnappy --enable-libsoxr --enable-libspeex --enable-libtheora --enable-libtwolame --enable-libvidstab --enable-libvo-amrwbenc --enable-libvorbis --enable-libvpx --enable-libwavpack --enable-libwebp --enable-libx264 --enable-libx265 --enable-libxavs --enable-libxvid --enable-libzimg --enable-lzma --enable-decklink --enable-zlib
  libavutil      55. 40.100 / 55. 40.100
  libavcodec     57. 66.106 / 57. 66.106
  libavformat    57. 58.100 / 57. 58.100
  libavdevice    57.  2.100 / 57.  2.100
  libavfilter     6. 67.100 /  6. 67.100
  libswscale      4.  3.101 /  4.  3.101
  libswresample   2.  4.100 /  2.  4.100
  libpostproc    54.  2.100 / 54.  2.100
[dshow @ 0000000000da6a80] DirectShow video devices (some may be both video and audio devices)
[dshow @ 0000000000da6a80]  "Logitech HD Webcam C510"
[dshow @ 0000000000da6a80]     Alternative name "@device_pnp_\\?\usb#vid_046d&pid_081d&mi_02#7&29fdfa74&0&0002#{65e8773d-8f56-11d0-a3b9-00a0c9223196}\{bbefb6c7-2fc4-4139-bb8b-a58bba724083}"
[dshow @ 0000000000da6a80] DirectShow audio devices
[dshow @ 0000000000da6a80]  "Microphone (HD Webcam C510)"
[dshow @ 0000000000da6a80]     Alternative name "@device_cm_{33D9A762-90C8-11D0-BD43-00A0C911CE86}\wave_{47BA1941-1678-4E33-8FB0-657C31D79FDA}"
```


__Sample command to publish device(s) to Red5 pro over RTMP__

__Windows__

```
ffmpeg -f dshow -i video="Logitech HD Webcam C510":audio="Microphone (HD Webcam C510)" -vcodec libx264 -pix_fmt yuv420p -s 640x480 -vb 500k -vprofile baseline -level 2.1 -acodec aac -ab 64000 -ar 48000 -ac 2 -strict experimental -f flv rtmp://127.0.0.1:1935/live/rtmpstream

```



__Sample command to publish device(s) to Red5 pro over RTSP__

__Windows__

```
ffmpeg -f dshow -i video="Logitech HD Webcam C510":audio="Microphone (HD Webcam C510)" -vcodec libx264 -pix_fmt yuv420p -s 640x480 -vb 500k -vprofile baseline -level 2.1 -acodec aac -ab 64000 -ar 48000 -ac 2 -strict experimental -f rtsp rtsp://127.0.0.1:8554/live/rtspstream

```


> It is important to note that we are re-encoding the raw data from camera/microphone as h264 + aac before transmitting it to Red5 pro.

> Depending on your os platform you can use a different audio library of aac For example on Linux, __libfdk-aac__ is preferred over the internal aac library.



### Publish from file



You can use FFmpeg to publish a media file as a live stream to red5 pro. Taking advantage of the vast range of decoders available in FFmpeg, we can read almost any file format and publish it to Red5 pro as an H264 + AAC stream.

Given below are sample commands to read a mp4 file and publish it to Red5 pro.


__Sample command to publish a file as a stream to Red5 pro over RTMP__

__Windows__

```
ffmpeg  -i C:\Users\rajde\Downloads\uscenes_h-264_hd_test.mp4  -vcodec libx264  -vb 500k -vprofile baseline -level 2.1 -acodec aac -ab 64000 -ar 48000 -ac 2 -strict experimental -f flv rtmp://127.0.0.1:1935/live/rtmpstream
```


__Linux__
```
ffmpeg  -i /home/rajdeeprath/Downloads/sample.mp4  -vcodec libx264  -vb 500k -vprofile baseline -level 2.1 -acodec libfdk_aac -ab 64000 -ar 48000 -ac 2 -f flv rtmp://127.0.0.1:1935/live/rtmpstream
```




__Sample command to publish a file as a stream to Red5 pro over RTSP__

__Windows__
```
ffmpeg  -i C:\Users\rajde\Downloads\uscenes_h-264_hd_test.mp4  -vcodec libx264  -vb 500k -vprofile baseline -level 2.1 -acodec aac -ab 64000 -ar 48000 -ac 2 -strict experimental -f rtsp rtsp://127.0.0.1:8554/live/rtspstream
```


__Linux__
```
ffmpeg  -i /home/rajdeeprath/Downloads/sample.mp4  -vcodec libx264  -vb 500k -vprofile baseline -level 2.1 -acodec libfdk_aac -ab 64000 -ar 48000 -ac 2 -f rtsp rtsp://127.0.0.1:8554/live/rtspstream
```



### Reading a stream from Red5 pro
---


There are times when you may want to read a stream from the Red5 pro server for subscribing/recording/re-streaming purpose. 


__Reading a RTMP Stream__

Compared to other media server the Red5 pro media server requires a specific amount of time delay for the handshake + resource discovery to be successful. This time delay is provided as `librtmp` parameter from within the FFmpeg command.


__Sample command to dump a live stream to a mp4 file.__

__Windows / Linux__

```
ffmpeg  -i "rtmp://127.0.0.1:1935/live/rtmpstream live=1 timeout=2" -acodec copy -vcodec libx264 -preset fast -f mp4 stream.mp4
```


> From ffmpeg guide : The FFmpeg's "" flag means to "Read input at native frame rate. Mainly used to simulate a grab device." i.e. if you wanted to stream a video file, then you would want to use this, otherwise, it might stream it too fast (it attempts to stream at line speed by default).

__Sample Output (Windows)__

```
ffmpeg version N-82597-gd316b21 Copyright (c) 2000-2016 the FFmpeg developers
  built with gcc 5.4.0 (GCC)
  configuration: --enable-gpl --enable-version3 --disable-w32threads --enable-dxva2 --enable-libmfx --enable-nvenc --enable-avisynth --enable-bzlib --enable-fontconfig --enable-frei0r --enable-gnutls --enable-iconv --enable-libass --enable-libbluray --enable-libbs2b --enable-libcaca --enable-libfreetype --enable-libgme --enable-libgsm --enable-libilbc --enable-libmodplug --enable-libmp3lame --enable-libopencore-amrnb --enable-libopencore-amrwb --enable-libopenh264 --enable-libopenjpeg --enable-libopus --enable-librtmp --enable-libschroedinger --enable-libsnappy --enable-libsoxr --enable-libspeex --enable-libtheora --enable-libtwolame --enable-libvidstab --enable-libvo-amrwbenc --enable-libvorbis --enable-libvpx --enable-libwavpack --enable-libwebp --enable-libx264 --enable-libx265 --enable-libxavs --enable-libxvid --enable-libzimg --enable-lzma --enable-decklink --enable-zlib
  libavutil      55. 40.100 / 55. 40.100
  libavcodec     57. 66.106 / 57. 66.106
  libavformat    57. 58.100 / 57. 58.100
  libavdevice    57.  2.100 / 57.  2.100
  libavfilter     6. 67.100 /  6. 67.100
  libswscale      4.  3.101 /  4.  3.101
  libswresample   2.  4.100 /  2.  4.100
  libpostproc    54.  2.100 / 54.  2.100
Metadata:
  type                  rtc
  audioBR               56.00
  videoBR               750.00
[flv @ 0000000000d36e60] video stream discovered after head already parsed
[flv @ 0000000000d36e60] audio stream discovered after head already parsed
Input #0, flv, from 'rtmp://127.0.0.1:1935/live/rtmpstream live=1 timeout=2':
  Metadata:
    type            : rtc
    audioBR         : 56
    videoBR         : 750
  Duration: N/A, start: 0.000000, bitrate: N/A
    Stream #0:0: Video: h264 (Constrained Baseline), yuv420p(progressive), 640x480, 30.30 fps, 62.50 tbr, 1k tbn, 60 tbc
    Stream #0:1: Audio: aac (LC), 48000 Hz, mono, fltp

> It is important to note the `librtmp` parameters `live=1` and `timeout=2`. These are params used by the `librtmp` module to access the rtmp stream from the Red5 pro server. without the `live` param FFmpeg attempts to access a VOD(video on demand) file by the same name as the live stream.
```

> Note: it is important to note that if you are unsure about the original codecs of the stream then it is always best to re-encode it to make it compatible with the format you are going to save it into.


__Reading an RTSP Stream__

Reading a stream using FFmpeg over RTSP is little different from the RTMP example. Here we don't use the `librtmp` module. Instead, FFmpeg makes use of its own internal RTSP reader.



__Sample command to dump a live stream to a mp4 file.__


__Windows / Linux__
```
ffmpeg  -i rtsp://127.0.0.1:8554/live/rtspstream  -acodec copy -vcodec copy -f mp4 stream.mp4
```


__Sample Output__

```
ffmpeg version N-82597-gd316b21 Copyright (c) 2000-2016 the FFmpeg developers
  built with gcc 5.4.0 (GCC)
  configuration: --enable-gpl --enable-version3 --disable-w32threads --enable-dxva2 --enable-libmfx --enable-nvenc --enable-avisynth --enable-bzlib --enable-fontconfig --enable-frei0r --enable-gnutls --enable-iconv --enable-libass --enable-libbluray --enable-libbs2b --enable-libcaca --enable-libfreetype --enable-libgme --enable-libgsm --enable-libilbc --enable-libmodplug --enable-libmp3lame --enable-libopencore-amrnb --enable-libopencore-amrwb --enable-libopenh264 --enable-libopenjpeg --enable-libopus --enable-librtmp --enable-libschroedinger --enable-libsnappy --enable-libsoxr --enable-libspeex --enable-libtheora --enable-libtwolame --enable-libvidstab --enable-libvo-amrwbenc --enable-libvorbis --enable-libvpx --enable-libwavpack --enable-libwebp --enable-libx264 --enable-libx265 --enable-libxavs --enable-libxvid --enable-libzimg --enable-lzma --enable-decklink --enable-zlib
  libavutil      55. 40.100 / 55. 40.100
  libavcodec     57. 66.106 / 57. 66.106
  libavformat    57. 58.100 / 57. 58.100
  libavdevice    57.  2.100 / 57.  2.100
  libavfilter     6. 67.100 /  6. 67.100
  libswscale      4.  3.101 /  4.  3.101
  libswresample   2.  4.100 /  2.  4.100
  libpostproc    54.  2.100 / 54.  2.100
[rtsp @ 00000000007c6c80] method SETUP failed: 461 Unsupported transport
Input #0, rtsp, from 'rtsp://127.0.0.1:8554/live/rtspstream':
  Metadata:
    title           : rtspstream
  Duration: N/A, start: 6461.310000, bitrate: N/A
    Stream #0:0: Audio: aac (LC), 48000 Hz, mono, fltp
    Stream #0:1: Video: h264 (Constrained Baseline), yuv420p(progressive), 640x480, 30 fps, 62.50 tbr, 90k tbn, 60 tbc
    
Press [q] to stop, [?] for help
frame=   31 fps= 21 q=-1.0 size=     111kB time=00:00:01.53 bitrate= 590.5kbits/s speed=1.02x    
```


__When reading stream over RTSP you may see this in the FFmpeg output :
`[rtsp @ 0000000000026c80] method SETUP failed: 461 Unsupported transport`. But the processing will resume nevertheless after a 1-second pause.__


> NOTE: Throughout the examples in this document, we will be reading a Red5 pro stream over RTMP to demonstrate various commands. You can use RTSP protocol as well if you wish to as explained earlier.



__Sample command to re-encode & dump an RTMP live stream to a mp4 file__


__Windows__

```
ffmpeg  -i "rtmp://127.0.0.1:1935/live/rtmpstream live=1 timeout=2" -vcodec libx264  -vb 500k -vprofile baseline -level 2.1 -acodec aac -ab 64000 -ar 48000 -ac 2 -strict experimental -preset fast -f mp4 stream.mp4
```

__Linux__

```
ffmpeg  -i "rtmp://127.0.0.1:1935/live/rtmpstream live=1 timeout=2" -vcodec libx264  -vb 500k -vprofile baseline -level 2.1 -acodec libfdk_aac -ab 64000 -ar 48000 -ac 2 -preset fast -f mp4 stream.mp4
```


__Sample command to re-encode & dump an RTSP live stream to a mp4 file__


__Windows__

```
ffmpeg  -i rtsp://127.0.0.1:8445/live/rtspstream -vcodec libx264  -vb 500k -vprofile baseline -level 2.1 -acodec aac -ab 64000 -ar 48000 -ac 2 -strict experimental -preset fast -f mp4 stream.mp4
```

__Linux__

```
ffmpeg  -i rtsp://127.0.0.1:8445/live/rtspstream -vcodec libx264  -vb 500k -vprofile baseline -level 2.1 -acodec libfdk_aac -ab 64000 -ar 48000 -ac 2 -preset fast -f mp4 stream.mp4
```



### Re-streaming using FFmpeg
---


Re streaming means re-transmitting stream packets. In a typical streaming environment, you can choose to re stream to the same media server with a different stream name and stream parameters or re stream to a completely different media server instance/type.  



__Sample command to re-stream a live stream back to Red5 pro with a new bitrate__

__Windows / Linux__

```
ffmpeg  -i "rtmp://127.0.0.1:1935/live/rtmpstream live=1 timeout=2" -vcodec libx264 -s 320x240 -vb 250k  -acodec copy -f flv "rtmp://127.0.0.1:1935/live/rtmpstream_250 live=1"
```



#### Multi Bitrate streaming

FFmpeg allows multiple outputs in a single command. This enables us to create different outputs with different encoding settings. Let us take a look at an example of multi-bitrate encoding using FFmpeg.


__Sample command to generate multi-bitrate streams from a live stream & publish it back to Red5 pro (Windows / Linux Ubuntu)__


__Windows__

```
ffmpeg  -i "rtmp://127.0.0.1:1935/live/rtmpstream live=1 timeout=2" -vcodec libx264 -s 640x480 -vb 500k  -acodec aac -strict experimental -ab 128k -f flv "rtmp://127.0.0.1:1935/live/rtmpstream_500 live=1" -vcodec libx264 -s 320x240 -vb 250k -acodec aac -strict experimental -ab 48k -f flv "rtmp://127.0.0.1:1935/live/rtmpstream_250 live=1"
```


__Linux__

```
ffmpeg  -i "rtmp://127.0.0.1:1935/live/rtmpstream live=1 timeout=2" -vcodec libx264 -s 640x480 -vb 500k  -acodec libfdk_aac -ab 128k -f flv "rtmp://127.0.0.1:1935/live/rtmpstream_500 live=1" -vcodec libx264 -s 320x240 -vb 250k -acodec libfdk_aac -ab 48k -f flv "rtmp://127.0.0.1:1935/live/rtmpstream_250 live=1"
```


#### Re-Streaming to Youtube


You can also re-stream a red5 pro stream to a different destination other than a red5 pro server. For example, you can use FFmpeg to re-stream a red5 pro stream to youtube.

> Note: You need to have a valid youtube account and depending on whether you are using the 'stream now' feature or 'event' based streaming you should have set up your channel options correctly.

Follow the youtube 'Encoder setup' guide properly and make a note of the 'Server URL' & 'Stream name/key' parameters.


__Sample command to re-stream a live stream to youtube from Red5 pro without re-encoding__


__Windows / Linux__

```
ffmpeg  -i "rtmp://127.0.0.1:1935/live/rtmpstream live=1 timeout=2" -vcodec copy -acodec copy -f flv "{Server URL}/{Stream name/key}"
```


__Sample command to re-stream a live stream to youtube from Red5 pro with re-encoding__

__Windows__

```
ffmpeg  -i "rtmp://127.0.0.1:1935/live/rtmpstream live=1 timeout=2" -vcodec libx264 -s 640x480 -vb 500k -acodec aac -strict experimental -ab 128k  -f flv "{Server URL}/{Stream name/key}"
```

__Linux__

```
ffmpeg  -i "rtmp://127.0.0.1:1935/live/rtmpstream live=1 timeout=2" -vcodec libx264 -s 640x480 -vb 500k -acodec libfdk_aac -ab 128k  -f flv "{Server URL}/{Stream name/key}"
```


### Miscellaneous examples
---

#### Embedding logo on live stream

FFmpeg also provides complex a/v filters which allow us to manipulate audio and video in a rather complex manner. We can use this to embed a png image as a brand logo on the live stream. Here we re-encode the stream to have the logo in each video frame and then package it along with the audio stream before publishing it to Red5 pro.

__Sample command to add logo to a live stream to a Red5 pro live stream and re-transmit it as a new stream__

__Windows__

```
ffmpeg  -i "rtmp://127.0.0.1:1935/live/rtmpstream live=1 timeout=2" -i M:\\workspace-ffmpeg\\red5pro_logo.png -filter_complex "overlay=0:0" -vcodec libx264 -acodec aac -strict experimental -ab 128k -f flv "rtmp://127.0.0.1:1935/live/rtmpstream_logo live=1"
```

__Linux__

```
ffmpeg  -i "rtmp://127.0.0.1:1935/live/rtmpstream live=1 timeout=2" -i M:\\workspace-ffmpeg\\red5pro_logo.png -filter_complex "overlay=0:0" -vcodec libx264 -acodec libfdk_aac -ab 128k -f flv "rtmp://127.0.0.1:1935/live/rtmpstream_logo live=1"
```


#### Recording & re-streaming at the same time


__Sample command to save a Red5 pro stream to disk and at the same time, re-stream it back to Red5 pro with a different bitrate__


__Windows__

```
ffmpeg  -i "rtmp://127.0.0.1:1935/live/rtmpstream live=1 timeout=2" -acodec copy -vcodec libx264 -preset fast -f mp4 stream.mp4 -vcodec libx264 -s 640x480 -vb 500k  -acodec aac -strict experimental -ab 128k -f flv "rtmp://127.0.0.1:1935/live/rtmpstream_500 live=1"
```


__Linux_

```
ffmpeg  -i "rtmp://127.0.0.1:1935/live/rtmpstream live=1 timeout=2" -acodec copy -vcodec libx264 -preset fast -f mp4 stream.mp4 -vcodec libx264 -s 640x480 -vb 500k  -acodec libfdk_aac -ab 128k -f flv "rtmp://127.0.0.1:1935/live/rtmpstream_500 live=1"
```



### Optimizing
---

You can further optimize FFmpeg commands to improving latency, processing speed, video quality, audio quality etc:. Here a few short-hand tips & recommendations on optimizations.

1. FFmpeg provides a flag `-tune zerolatency` to reduce latency on the video processing. Although not a magic wand, you can always try it on your own to see if it makes a difference.

Reference: [https://trac.ffmpeg.org/wiki/StreamingGuide](https://trac.ffmpeg.org/wiki/StreamingGuide)

2. FFmpeg provides presets to determine frame processing speed. Sometimes a higher speed may skip frame details when reading & processing.On the other hand, slow processing may add to overall latency. Based on your use case and stream content you can select an optimal `preset` in your FFmpeg command.


3. The Newer versions of FFmpeg include multithreading support which can take advantage of a multi-core processor more efficiently. You can read more about it in the [official page](https://trac.ffmpeg.org/wiki/StreamingGuide#CPUusageFilesize).


4. When re-encoding take special care to match your video frame rate & audio sample rate properly otherwise you may run into a/v sync issues.


### Conclusion
---

FFmpeg is a great open source tool to read/write/manipulate live & recorded streams, and as it may seem it checks most of the boxes. However, you will notice that there are some latency issues (which can be adjusted with more FFmpeg flags but not perfected) when using FFmpeg with Red5 pro and also you have to deal with security on your own. For a standard workflow, it is recommended that you use the [Red5 pro HTML5 SDK](https://www.red5pro.com/docs/streaming/web.html) (for WebRTC) and the Red5 pro mobile SDKs for [Android](https://www.red5pro.com/docs/streaming/android.html)/[IOS](https://www.red5pro.com/docs/streaming/ios.html) streaming for best results.

Having said that FFmpeg is always a great tool for streaming and I recommend exploring more FFmpeg commands involving a/v filters to test the capabilities of this beast.


