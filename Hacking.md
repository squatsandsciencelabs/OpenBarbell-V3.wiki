<h3>Hacking your device</h3>
<blockquote>
<strong>How do I hack my device?</strong>

<nowiki>** DISCLAIMER: WE DO NOT RECOMMEND YOU TAKE APART YOUR DEVICE **</nowiki>

We're glad you asked! OpenBarbell is Arduino compatible, has a totally open source design and a completely open source app (if it's not released, we're working on it!). That means there are a ton of ways you can tinker with your device! The best place to start is the [http://squatsandscience.com/wikibarbell/index.php?title=V0.25#Instructions V0.25 Instructions], which will show you how the meat of an OpenBarbell is made.

If you're looking to hack the firmware head over to the [https://github.com/RFduino/RFduino/blob/master/README.md RFduino Readme on GitHub] to get started. You can play with the velocity detection algorithm, send more robust velocity data to the app, display all kinds of information to the screen, program visual cues at certain points of the lift, create a visual metronome for tempo squats, the opportunities are endless!

If you're looking to hack the app, which is where we think the most exciting features can be implemented, check back here soon for more information as we are deep into development as we speak. If you think you can help the team we'd love to hear from you, send us an email at contact@squatsandscience.com.

<strong>Does this stuff void my warranty?</strong>

<nowiki>** DISCLAIMER: WE DO NOT RECOMMEND YOU TAKE APART YOUR DEVICE **</nowiki>

Remember, OpenBarbell doesn't have a standard warranty. It comes with very limited support (outlined above) and a 14 day return policy. That being said, I can split this answer into two sections.

<strong>Hardware:</strong>

If you decide to modify the hardware and break something, we will do our best to make you replacement parts (at close to cost) but we cannot guarantee you parts or fix your device for you for free. We build the device to last, but we can't compensate for your possible lack of DIY skills. If you NEED to hack the hardware or manufacture your own replacement parts, our housing and PCB CAD files are all available via our GitHub page.

<strong>Firmware & Electronics:</strong>

Again, we aren't sure how good your hobby electronics skills are, so we can't guarantee our board can make it through bouts with your soldering iron. Upgrading your battery, adding LED's, installing a buzzer are all things that we would not be able to support if it were to go wrong. The same goes for firmware, if you are clever enough you can probably find a way to burn out your PCB via firmware change. We will however support any upgrade to official Squats & Science firmware updates. If you verify that your issue was caused directly because of a firmware update we will do our best to correct the situation.

<strong>How do I update my firmware?</strong>

Updating firmware is a little involved, and not for the faint of heart. If you're familiar with Arduino and can navigate a breadboard it isn't too bad. It requires the following parts:



One OpenBarbell

[https://www.sparkfun.com/products/10031 One MicroUSB Breakout Board]

[http://www.rfduino.com/product/rfd22121-usb-shield-for-rfduino/ One RFduino USB Shield] (or other FTDI board)

[https://www.sparkfun.com/products/12002 One Breadboard]

[https://www.sparkfun.com/products/12794 Jumper Wires]


<ol>
<li>Follow the guide [https://github.com/RFduino/RFduino here] (scroll down) to both install the Arduino IDE (if you haven't already) and RFduino compatibility.</li>
<li>Grab the latest firmware from our [https://github.com/seminolemuscle/V1.0 GitHub].
<li>Download the [http://squatsandscience.com/wp-content/uploads/2015/07/OpenBarbell-Libraries-1.zip OpenBarbell required libraries] and paste them into your Arduino libraries folder.
<li>Put together your breadboard
<ol>
<li>Wire the MicroUSB breakout to the RFduino USB Shield in the following configuration (MicroUSB Breakout --> RFduino USB Shield) ([http://squatsandscience.com/wp-content/uploads/2015/07/RFduino-USB-Shield-schematic.png see the RFduino USB Shield schematic here])
<ol>
<li>D+ --> GPIO0</li>
<li>D- -->GPIO1</li>
<li>ID --> RESET</li>
<li>GND --> GND</li>
<li>VCC --> +3V</li>
</ol>
<li>Plug the RFduino MicroUSB Shield into your computer, go into the Arduino IDE and navigate to Tools --> Board and choose "RFduino", and select your COM port (you may need trial and error to pick the correct one).</li>
<li>Plug the MicroUSB Breakout into your OpenBarbell.</li>
</ol>
<li>Upload code!</li>
</ol>
</blockquote>

