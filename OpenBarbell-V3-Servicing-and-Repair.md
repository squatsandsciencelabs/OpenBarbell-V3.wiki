<h3>Servicing and Repair</h3>
<blockquote>
<strong>EDIT What happens if a part breaks or malfunctions?</strong>

If your item breaks or is in need of a specific part, you have a couple of choices. OpenBarbell is totally open from head to toe so from day one you have the ability to modify, improve, or fix your own device. Search the forum or write a post and we will instruct you on the best course of action. If it turns out we have the ability to supply a spare part or can fix it ourselves, you can send the unit to us and we will fix it at no cost (but we cannot cover the shipping). Since the device is also totally open source, we hope others who may be more technically inclined can pitch in to help others in case of VBT emergencies.

<strong>EDIT What happens if my string breaks?</strong>

OpenBarbell is made with a very durable half millimeter Kevlar string. It has been tested for almost a year in these devices with very little signs of wear. That being said, we know somebody out there will put the string through the gauntlet so we installed a few fallback solutions.

A common area of wear for the string is at the top where it rubs on the bar. If you see it getting precariously thin, you can cut it off and tie the bar clip lower. There are a few extra turns of string on the spool, so you can unfurl a turn or so and you won't lose any string travel. There will be a tutorial for this soon!

If you need to restring the device, the entire center assembly comes off and you'll have access to the spool. A tutorial will be available for this as well.

<strong>Are my magnets supposed to spin in place?</strong>

Don't worry, nothing is wrong with your unit. In our effort to allow easy disassembly, we used screws at the bottom that do not have nylon locking nuts. They'll stay put, but over time they will move around by a fraction of a turn. This doesn't impact the units ability to maintain its magnetic attachment to a ferrous base object. We encourage owners NOT to tighten these bolts, as you can over-tighten them and cause the top part to break.

<strong>EDIT How resilient is OpenBarbell V3?</strong>

We hope you've noticed how sturdy OpenBarbell feels, but we hope you also know that this device is hand made by the Squats & Science team and isn't your ordinary consumer device. It was built to be kept in your gym bag and will last as long as you keep good care of it. Think of OpenBarbell as a fine hand made sports car.  It's beautiful, high performance and rock solid but you probably shouldn't go off-roading with it.

<strong>EDIT Why is my spindle wobbly, and is that OK?</strong>

We evaluated several manufacturing techniques for OpenBarbell. The laser cutter turned out to be our best bet for a high accuracy low cost device. The problem with laser cutters is the optics create a conical beam for cutting, not the super straight laser beam people imagine.

Laser beam cutting edge.
This causes the edge of some parts to be a little crooked, and moving parts to be a little wobbly. We evaluated this fact when deciding to use laser cutting for our manufacturing and it doesn't effect the accuracy or consistency of our device in any way. For more information about how our device works, see the "How does the device work" question.
</blockquote>
<h3>Hacking your device</h3>
<blockquote>
<strong>EDIT How do I hack my device?</strong>

<nowiki>** DISCLAIMER: WE DO NOT RECOMMEND YOU TAKE APART YOUR DEVICE **</nowiki>

We're glad you asked! OpenBarbell V3 is Arduino compatible, has a totally open source design and a completely open source app (if it's not released, we're working on it!). That means there are a ton of ways you can tinker with your device! The best place to start is the <a href="http://squatsandscience.com/wikibarbell/index.php?title=V0.25#">Instructions V0.25 Instructions</a>, which will show you how the meat of an OpenBarbell is made.

If you're looking to hack the firmware head over to the <a href="https://github.com/RFduino/RFduino/blob/master/README.md">RFduino Readme on GitHub</a> to get started. You can play with the velocity detection algorithm, send more robust velocity data to the app, display all kinds of information to the screen, program visual cues at certain points of the lift, create a visual metronome for tempo squats, the opportunities are endless!

If you're looking to hack the app, which is where we think the most exciting features can be implemented, check back here soon for more information as we are deep into development as we speak. If you think you can help the team we'd love to hear from you, send us an email at contact@squatsandscience.com.

<strong>Does this stuff void my warranty?</strong>

<nowiki>** DISCLAIMER: WE DO NOT RECOMMEND YOU TAKE APART YOUR DEVICE **</nowiki>

Remember, OpenBarbell V3 doesn't have a standard warranty. It comes with very limited support (outlined above) and a 14 day return policy. That being said, I can split this answer into two sections.

<strong>Hardware:</strong>

If you decide to modify the hardware and break something, we will do our best to make you replacement parts (at close to cost) but we cannot guarantee you parts or fix your device for you for free. We build the device to last, but we can't compensate for your possible lack of DIY skills. If you NEED to hack the hardware or manufacture your own replacement parts, our housing and PCB CAD files are all available via our <a href="https://github.com/seminolemuscle">GitHub page</a>. The V3.0 and V1.0 units share the same PCB.

<strong>Firmware & Electronics:</strong>

Again, we aren't sure how good your hobby electronics skills are, so we can't guarantee our board can make it through bouts with your soldering iron. Upgrading your battery, adding LED's, installing a buzzer are all things that we would not be able to support if it were to go wrong. The same goes for firmware, if you are clever enough you can probably find a way to burn out your PCB via firmware change. We will however support any upgrade to official Squats & Science firmware updates. If you verify that your issue was caused directly because of a firmware update we will do our best to correct the situation.

<strong>EDIT FOR NEW LINKS How do I update my firmware?</strong>

Updating firmware is a little involved, and not for the faint of heart. If you're familiar with Arduino and can navigate a breadboard it isn't too bad. It requires the following parts:



One OpenBarbell V3

<a href="https://www.sparkfun.com/products/10031">One MicroUSB Breakout Board</a>

<a href="http://www.rfduino.com/product/rfd22121-usb-shield-for-rfduino/"> One RFduino USB Shield</a> (or other FTDI board)</a>

<a href="https://www.sparkfun.com/products/12002"> One Breadboard </a>

<a href="https://www.sparkfun.com/products/12794"> Jumper Wires </a>


<ol>
<li>Follow the guide <a href="https://github.com/RFduino/">RFduino here</a> (scroll down) to both install the Arduino IDE (if you haven't already) and RFduino compatibility.</li>
<li>Grab the latest firmware from our <a href="https://github.com/seminolemuscle/V1.0"> GitHub </a>.
<li>Download the <a href="http://squatsandscience.com/wp-content/uploads/2015/07/OpenBarbell-Libraries-1.zip"> OpenBarbell V3 required libraries </a> and paste them into your Arduino libraries folder.
<li>Use Git to clone or <a href="https://github.com/fullerth/Filters/archive/bb959e7.zip"> unzip a copy </a> of the <a href="https://github.com/fullerth/">Filters</a> Filters Library into your Arduino libraries folder.
<li>Put together your breadboard
<ol>
<li>Wire the MicroUSB breakout to the RFduino USB Shield in the following configuration (MicroUSB Breakout --> RFduino USB Shield) (<img src="http://squatsandscience.com/wp-content/uploads/2015/07/RFduino-USB-Shield-schematic.png"> see the RFduino USB Shield schematic here)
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
</blockquote>``