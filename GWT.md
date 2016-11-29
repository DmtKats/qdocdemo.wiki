# Introduction

Qtechnology provides an easy interface for working with the cameras.

The camera interface is a web based solution built using GWT. It is accessible through the port 80 (default web port) at the camera IP address. The camera runs a web server and any client on the same network can connect to it using a web browser.

The camera interface allows the user to:
- View a live stream from the camera
- Download JPEG, PPM and RAW images from the camera
- Access to all [Video4Linux](https://github.com/DmtKats/qdocdemo/wiki/Video4Linux) controls
- Easy setup of different settings like: framerate, exposure time, image size (and cropping area), adjust white balance, etc

It also has some utilities for analyzing the images: histogram, color mapping, sharpness (focus) measurements, etc.

Moreover, it also allows for some simple image manipulations like contrast enhancement and image subtraction.