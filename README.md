# Usage

No install. Just download the single file and run it with ``sudo python3``.
Whenever you want to have your touchpad in absolute mode, use *Left
Control*. You can change the file if you want another key.

Things to maybe change if the input feels off:
- screen_width, screen_height: (line 63) you need to make sure you put your
screen resolution in the script (default 1920x1080p). Otherwise, where
you draw on the touchpad won't correspond to the portion of the
screen where it is supposed to be drawn.

- MOUSE_PRESS_DELAY: (line 136) I added a little delay between when
the finger touches the pad and when the mouse1 input gets held. This
is because if there is no delay, the computer thinks you dragged your
hand from one place to another and so it will draw a line between
those points. You obviously don't want that, so add a little delay.
Default 50ms.

- SMOOTHING_FACTOR: (line 144) I noticed while drawing, that sometimes
my hand would shake a lot. I added some smoothing just because.
Default 0.4. 

- touchpad.grab(): (line 153) I like access to my gestures while
drawing, so I don't grab the touchpad. If you like to grab it, simply
uncomment the line. I figured I was the odd one, so I added it to save
you some time.

- ecods.KEY_LEFTCTRL: (line 108, 181) I like left control to toggle
between normal mode and absolute. You can change it if you want.

# Background

I was looking for a way to quickly annotate a pdf. I personally almost
never need to draw something, and I usually annotate using libreoffice
draw or something like that. Maybe once in a blue moon do I have to
sketch something. Usually screenshotting graphs from GeoGebra is
easier, but I would like the option to be able to draw.

Unfortunately, my laptop was not a convertable and had no touch
screen. Since I almost never need those features, I didn't think about
it much when buying. But I would still like to have the feature in a
pinch.

There didn't seem to be any application that could do what I want,
except [fingerpaint](https://github.com/Wazzaps/fingerpaint).

Fingerpaint is excellent; way less buggy than this. The problem is,
everytime you draw something, it is saved as a png. Your mouse inputs
are not interpreted in absolute position on another app. I would like
a program that just turned the relative position of my touchpad into
an absolute position of my touchpad, like a graphics tablet, so I
could use it in any app, most specifically on Xournalpp so that I can
doodle on my professor's presentation PDF. So, I hacked something
together in one day.

Don't use it if you can't parse Python. It is buggy and jittery, and
you have to change quite a few numbers to see if it "feels" right on
your touchpad.
