# Introduction

Taken from the GStreamer [main page](https://gstreamer.freedesktop.org/):

>What is GStreamer?
>
>GStreamer is a library for constructing graphs of media-handling components. The applications it supports range from simple Ogg/Vorbis playback, audio/video streaming to complex audio (mixing) and video (non-linear editing) processing.
>
>Applications can take advantage of advances in codec and filter technology transparently. Developers can add new codecs and filters by writing a simple plugin with a clean, generic interface.

GStreamer is released under the LGPL.

For more information you can go [here](https://gstreamer.freedesktop.org/features/index.html)

# Installation

Installing GStreamer on Linux can be done using the package manager, in our case apt. All you need to do is:

```Bash
apt-get update
apt-get install gstreamer1.0
```