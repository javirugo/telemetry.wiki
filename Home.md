# Telemetry Project

This is a small personal project for adding sensors to my racing motorbike (a Kawasaki ZX6R 2008), to get metrics when I race in tracks and study this information to improve my racing skills... like... when I make a faster lap I want to check why: did I brake later before turns? did I take any of the turns in higher speed than before? did I use a slightly different line to approach the turns? and so on...

For this I'm starting with a Raspberry Pi 3 for data logging (using a php or python app) and one or two arduinos to read from sensors and from the bike ECU and send the information to the Pi.

Here's a video of the first test in the Almeria track, it didn't go very well :-D as the bike ECU stopped the KDS port in a few minutes... but as I only can test the whole system in racing tracks (I can't use this bike in the street), and this was the very first test, I was kind of happy that some of the parts worked!

[https://www.youtube.com/watch?v=QEx7VCoorKY](https://www.youtube.com/watch?v=QEx7VCoorKY)
(see also the video description, it includes an explanation on how this test went)

In the second test, I improved the video, audio and gps precision, but I only used gps, laptimer, camera and microphone (no ECU datalogging and no sensors) until I fix some things... Here's a video:
[https://www.youtube.com/watch?v=HatByV_h9M8](https://www.youtube.com/watch?v=HatByV_h9M8)

More tests to come with several improvements!

## GPS

The most important sensor for me to start with is the GPS, as I first can use it as laptimer and get things like: laptime (obviously), gps speed (real speed) at any point of the track, the exact line I'm using, etc... For this I'm using a UBLOX M8N gps attached directly to the Raspberry Pi. This specific GPS has a really high rate, allowing me to get a maximum of 18 reads per second. I read the data from the GPS using a python thread that updates some "main class" properties on every gps read, to afterwards use another thread to read those properties and save them into a database or text file. Please see for example [https://github.com/javirugo/telemetry/blob/master/zx6r_qt/threads.py](https://github.com/javirugo/telemetry/blob/master/zx6r_qt/threads.py) (the GPSThread class).

## ZX6R ECU (the KDS port)

The most difficult part but also one of the most interesting parts for me is the input from the motorbike's ECU. I want to read the RPMs, speed, throttle position and current gear from the motorbike to, together with the GPS coords, know how fast I'm going on each point of the track, how I reduce gears, how I accelerate and so on...

For this I had to do use an SI9243AEY chip to be able to talk to the KDS (Kawasaki Diagnostics System) via serial.
Here are a couple pictures of the 9243 chip wired to an Arduino Pro Mini (with also an RTC device attached):
![](https://github.com/javirugo/telemetry/raw/master/DOC/KDS/IMG-0406.JPG)
![](https://github.com/javirugo/telemetry/raw/master/DOC/KDS/IMG-0399.JPG)

Here's a diagram on how it is wired (to an Arduino Uno that I never used, I preferred to use a Pro Mini cause of its tiny size with very similar specs):
![](https://github.com/javirugo/telemetry/raw/master/DOC/KDS/Circuit_schem.png)

And here's the arduino class I did to read from the device: [https://github.com/javirugo/telemetry/tree/master/arduino/lib/KDSPort](https://github.com/javirugo/telemetry/tree/master/arduino/lib/KDSPort)

It's important to say that after a long investigation on how to talk to the bike's ECU, this is the forum thread that I was lucky to find, from where I got the SI9243AEY idea, some sample diagrams, detailed info about the KDS protocol messages, and from when I copied some of the arduino code: http://ecuhacking.activeboard.com/t56234221/kds-protocol/ . I tried to sign in to share my stuff and to thank the guys for sharing their findings, but it seems that the forum is abandoned or kind of private, your sign-in request has to be approved by admins and I never got any response :-( Anyway, thanks a lot [ECUHacking](http://ecuhacking.activeboard.com/)!

## Accelerometer / Gyroscope

Attached to the Arduino I use for the KDS readings, I have an MPU-6050 accelerometer + gyroscope that I use to get the "pitch" and "roll" and calculate the leaning angle and the breaking/accelerating G-Forces.

It's being very difficult to get proper metrics from this one, as the motorbike vibrations make the values almost unusable... I even used layers and layers of foam and rubber to try to stabilize a bit the sensor, but I still didn't success much with this, I'm working on it...

## The GUI

The idea for a GUI is to create a small desktop application, and use a VNC connection to the Raspberry Pi (using the Pi's wifi device) to open the GUI app from an old mobile phone attached to the motorbike handle bar (this way I can see the lap times I do on real time while racing).

For this I created a small pyqt app that controls all the threads for metrics gathering and data logging: [https://github.com/javirugo/telemetry/tree/master/zx6r_qt](https://github.com/javirugo/telemetry/tree/master/zx6r_qt) (the main class is in the zx6r.py file).

Here's a small video of how the GUI app looks like, showing the main screen with "Last lap time" and "Fastest lap time", and a second screen to display in real time the metrics from the GPS, from the accelerometer + gyroscope and from the bike ECU (sorry for the bad quality): https://drive.google.com/open?id=0B9UoFXZkJk_ld01XM0g0VEtZbmc

This was the first video I recorded of the working system the night before the first real test on the Almeria track next morning, but when I tried to turn on the bike, the bike's battery was out of power and everything failed... fortunately it helped me see that I had to re-charge the battery before going to Almeria! I'll try to record new videos with better quality and everything working well, as soon as I have time to re-attach again all devices to the bike :-)
