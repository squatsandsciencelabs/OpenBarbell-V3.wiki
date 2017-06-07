<h2> Loading Code </h2>


The purpose of this brief tutorial is to demonstrate how to upload code to an OpenBarbell unit made at home, or modified by an owner. Before we begin, please read our [http://squatsandscience.com/wikibarbell/index.php?title=V1.0#Warranty Warranty]

&nbsp;

To load code on your device you need a few things:
<ol>
	<li>Female to male USB cord</li>
	<li>[http://www.rfduino.com/product/rfd22121-usb-shield-for-rfduino/ RFduino USB Breakout Board] ([http://forum.rfduino.com/index.php?topic=75.0  or another FTDI Breakout Board]</li>
	<li>[https://www.sparkfun.com/products/10031 MicroUSB Breakout Board] (or you can find one online that requires no soldering)</li>
	<li>Breadboard</li>
	<li>Female to male breadboard jumper wires</li>
</ol>
&nbsp;

Essentially what we're doing is connecting the RFduino on your device to an FTDI breakout board. We routed the appropriate pins to the spare microUSB pins on the board for easy access, but don’t go plugging it into your computer. We need to get those pins hooked up to your FTDI board to convert it to a language your computer can understand. You need 5 pins to program an RFduino, GND, VCC, TX, RX, and RESET. TX and RX are hooked up to pins GPIO0/1 so they are routed to USB pins D+ and D-. The most convenient way to access these pins is to split a USB cord, but most USB cords do not utilize the ID pin and therefore do not have a 5th wire. If you do not have a 5 pin microUSB cable, you need a microUSB breakout board to have access to these pins. See the schematic below for reference.

&nbsp;

<img src="http://squatsandscience.com/wp-content/uploads/2016/01/GPIO_to_USB2.png" height="632" width="476"> 

VUSB above is the vertical USB port on the top of OpenBarbell. This will match with the labeled pins on the microUSB breakout board. Those pins need to be routed to the same pins on the RFduino USB Shield.

&nbsp;

Once that is set up, you should head over to the [https://github.com/RFduino/RFduino Getting Started page of the Rfduino Github]. That will walk you through downloading and setting up an RFduino compatible version of the Arduino IDE. You can run a default RFduino example to blink the OpenBarbell LED on pin 2. If you can get that to work, you're ready to download our code and libraries. Several of them are slightly modified to fit our exact needs, or to fix a few issues we found along the way. [http://squatsandscience.com/wp-content/uploads/2016/03/OpenBarbell-Libraries-Modified.zip You can find the modified libraries here]. Place them alongside your other Arduino libraries in your installation folder.

&nbsp;

Last but not least, grab our firmware off of GitHub and upload it onto your device. [https://github.com/seminolemuscle/V1.0/blob/BlueToothFloatingPt/Arduino%20Code/OpenBarbellV1.0/OpenBarbellV1.0.ino Our latest revision can be found here].

&nbsp;

We'll be writing a more detailed calibration method in the near future, but for now the following should suffice. If you're re-loading firmware onto a device you purchased, contact us for your tic length, we will give you a very accurate number you can use in your code for your specific device.

&nbsp;
<ol>
	<li>Place a caliper above your device (MINIMUM 12 inch caliper, the longer it is the more accurate your calibration will be) and have the string follow the caliper precisely. Do this several times around the maximum caliper displacement and record the ROM from the device, and the displacement from the caliper.</li>
	<li>We set the default tic length (string displacement between encoder readings) at 2.667 mm. Take each ROM you recorded and divide it by the tic length, then round to the nearest whole number. This represents the number of encoder readings.</li>
	<li>Next, divide each caliper displacement by the corresponding number of encoder readings. This will give you a new tic length. Average each of your recorded tic lengths (since you did the measurement several times) and this will be your new ticLength variable on line 56 of our code.</li>
	<li></li>
</ol>
That's it! Go lift some weights, and make sure to sign up for [http://squatsandscience.com/velocity_tracking/ Squats &amp; Science Velocity Tracking] so we can help you optimize your training!

<h2>Bluetooth Communication</h2>

What really unlocks some great potential with the OpenBarbell is the ability to take the information off the unit for use online or in an app and to set configurable values. In order to accomplish this the device utilizes BLE (Bluetooth Low Energy) to talk with a paired phone.

&nbsp;

<hr />

&nbsp;
<h3>(OpenBarbell --&gt; Phone)</h3>
By default the device will transmit limited information to a paired phone at the end of a rep. All of the information calculated on the device will be sent but the raw times between the encoder ticks will be compressed. The limitation imposed on this transmission is the amount of time necessary to send the requested data and the battery drain resulting from continuously broadcasting via bluetooth. In order to ensure we do not miss a rep and/or to ensure that we are not transmitting at the start of a rep we have kept default transmissions to a minimum.

The following is a breakdown of how the data is transmitted to the phone in the order that the phone receives it
<h4>-1234</h4>
<blockquote>This is a unique number sequence that will signify to the app (and to the person looking at the data) that the rep has begun. Data transmission is then held until the rep is complete.</blockquote>
<h4>Rep #</h4>
<blockquote>Once the rep is complete there will be a string of data coming to the phone. The first piece of data coming is the "Rep #" - this number corresponds to the "Rep #" displayed on the unit.</blockquote>
<h4>Avg Velocity</h4>
<blockquote>This is the average velocity during the rep as calculated on the device.</blockquote>
<h4>ROM (Range of Motion)</h4>
<blockquote>This is the distance traveled, in mm, through the rep</blockquote>
<h4>Peak Velocity</h4>
<blockquote>This is the peak instantaneous velocity during the rep as calculated on the device.</blockquote>
<h4>Peak Velocity Location</h4>
<blockquote>This is the location, expressed as a percentage, at which the peak velocity occurred. For example, if the peak velocity location was "63%" with a ROM of "1000 mm" then the peak velocity location occurred at 63% of 1000 mm or 630 mm into the rep.</blockquote>
<h4>-9999 (Start compression data)</h4>
<blockquote>This is a unique number sequence to signify that the "Compression Data" transmission will now begin</blockquote>
<h4># of ticks counted</h4>
<blockquote>As discussed above, by default, only a sample of the total lift will be sent over to the phone to conserve transmission time and battery life. The "# of ticks counted" corresponds to the frequency at which we log the data to be sent.

For example, if this said "5" then that would mean every 5th tick of the encoder we would save the value - as in...

<span style="color: #ff6600;">Tick #1 - Not Saved, Tick #2 - Not Saved, Tick #3 - Not Saved, Tick #4 - Not Saved,</span> <span style="color: #99cc00;">Tick #5 - Saved,</span>  <span style="color: #ff6600;">Tick #6 - Not Saved, Tick #7 - Not Saved, Tick #8 - Not Saved, Tick #9 - Not Saved,</span> <span style="color: #99cc00;">Tick #10 - Saved, <span style="color: #ff6600;">Tick #11 - Not Saved, Tick #12 - Not Saved, Tick #13 - Not Saved, Tick #14 - Not Saved,</span> <span style="color: #99cc00;">Tick #15 - Saved,</span></span> <span style="color: #99cc00;"><span style="color: #ff6600;">Tick #16 - Not Saved, Tick #17 - Not Saved, Tick #18 - Not Saved, Tick #19 - Not Saved,</span> Tick #20 - Saved, </span>etc....

Then when the values are sent over they are sent in order that they were saved. So for the above example of "5 ticks" the string of compressed data would be .... Tick #5, Tick #10, Tick #15, Tick #20, Tick #25, etc...

In order to the get the compression ratio, divide one by the "# of ticks counted". So, continuing with our above example of 5, the compression ratio would be 1/"# of ticks counted" or 1/5 ticks would be counted or a net result in 20% of the available data being sent.</blockquote>

<h4>Precision of Compressed Values</h4>
<blockquote>Another way we compress the data being sent is to utilize all the available size in the data types being sent to the device.

For example,  say we wanted to send two DTs worth of information to the device. DT1 has a value of "100 ms" while DT2 has a value of "140 ms". We could send the first DT, DT1, followed by the second DT, DT2 - that would look something like this...
<p style="text-align: center;"><strong><span style="color: #99cc00;">***START TRANSMISSION***</span></strong></p>
<p style="text-align: center;"><strong><span style="color: #ffcc00;">MESSAGE 1 : <span style="color: #ff6600;">DT1</span></span></strong></p>
<p style="text-align: center;"><strong><span style="color: #ffcc00;">MESSAGE 2: <span style="color: #ff6600;">DT2</span></span></strong></p>
<p style="text-align: center;"><strong><span style="color: #99cc00;">***END TRANSMISSION***</span></strong></p>
This would be fine and it would work for such a short string but when we start having to send over many hundreds of values it can really slow things down. We can save on transmission time by compressing both DTs into one message...here's the underlying principle...

The data type that BLE uses to send its data is called a Floating Point Number - [https://en.wikipedia.org/wiki/Single-precision_floating-point_format Here's a good write up on Floating Point Numbers from Wikipedia]. In it's simplest embodiment, the floating point number can represent a value with 8 locations for digits where we can choose to put the decimal place wherever we would like within/outside those 8 locations. See the picture below for an explanation...

&nbsp;

<p style="text-align: center;"><img src="http://squatsandscience.com/wp-content/uploads/2016/03/FloatingPointExplanation-1.png" height="596" width="600"></p>


As you can see above, this data type can be used to represent very large numbers (1,075,270) as well as very small numbers (.34375). However, we should also notice that regardless of the value of the number (i.e. 100 or 1,075,270), all 8 positions of the data type will be utilized regardless if there is meaningful information in those positions. One way to think about this is by placing leading zeros in front of the values. For example, 100 is represented as 00000100 and 1,075,270 is represented as 01,075,270. Thus, a value of 100 and 1,075,270 have the same size in terms of the amount of data being sent over bluetooth. So this brings us to how we might utilize this information to compress the data via bluetooth.

If we go back to our original example of DT1 and DT2 (100 ms and 140 ms, respectively) now we know that it will actually look like this...
<p style="text-align: center;"><strong><span style="color: #99cc00;">***START TRANSMISSION***</span></strong></p>
<p style="text-align: center;"><strong><span style="color: #ffcc00;">MESSAGE 1 : <span style="color: #ff6600;">00000100</span></span></strong></p>
<p style="text-align: center;"><strong><span style="color: #ffcc00;">MESSAGE 2: <span style="color: #ff6600;">00000140</span></span></strong></p>
<p style="text-align: center;"><strong><span style="color: #99cc00;">***END TRANSMISSION***</span></strong></p>
Let's combine both of those numbers into one number by dividing the second number by 10,000 (to shift the decimal places over 4 values) and add it to the first. Now we'll have DT1+DT2/10,000 = 100 + 140/10,000 = 100 + .0140 = 100.0140. And voila, we've turned two numbers into one number and we can easily separate them as well. Let's see what his new transmission might look like...
<p style="text-align: center;"><strong><span style="color: #99cc00;">***START TRANSMISSION***</span></strong></p>
<p style="text-align: center;"><strong><span style="color: #ffcc00;">MESSAGE 1 : <span style="color: #ff6600;">0100.0140</span></span></strong></p>
<p style="text-align: center;"><strong><span style="color: #99cc00;">***END TRANSMISSION***</span></strong></p>
Just for one more example, lets compress the following string of numbers and send them over... 123, 52, 5124, 62, 462, 688, 123, 2, 4123,6252 ... if we apply the same compression above to these values then we would get the following message...
<p style="text-align: center;"><strong><span style="color: #99cc00;">***START TRANSMISSION***</span></strong></p>
<p style="text-align: center;"><strong><span style="color: #ffcc00;">MESSAGE 1 : <span style="color: #ff6600;">0123.0052</span></span></strong></p>
<p style="text-align: center;"><strong><span style="color: #ffcc00;">MESSAGE 2 : <span style="color: #ff6600;">5124.0062</span></span></strong></p>
<p style="text-align: center;"><strong><span style="color: #ffcc00;">MESSAGE 3: <span style="color: #ff6600;">0462.0688</span></span></strong></p>
<p style="text-align: center;"><strong><span style="color: #ffcc00;">MESSAGE 4 : <span style="color: #ff6600;">0123.0002</span></span></strong></p>
<p style="text-align: center;"><strong><span style="color: #ffcc00;">MESSAGE 5: <span style="color: #ff6600;">4123.6252</span></span></strong></p>
<p style="text-align: center;"><strong><span style="color: #99cc00;">***END TRANSMISSION***</span></strong></p>
FANTASTIC! We did it, right?! Yeah, of course we did! So we've been talking a lot about "compression" but we still haven't touched on what the "Precision of Compressed Values" is...for that we have to did just a little bit deeper to understand.

One of the main things measured on the device is the amount of time in microseconds between "ticks" of the encoder. Yeah, microseconds, as in there are 1 million of them per second. As you can imagine that number gets very large very fast - this number can actually get up to 4,294,967,296 which is ~4.3 trillion microseconds or about ~4,294 seconds or ~72 minutes.

For a realistic scenario, let's say the average speed of a 1 meter ROM lift is .75 m/s. Some simple math tells us that the time of the lift is about 1.33 seconds [(1 meter)/(.75 meter/second)=~1.33 seconds]. We can do some more math to calculate how many ticks occurred during that lift since we know there are roughly 2.667 mm/tick to figure out there was roughly 374 ticks [1 meter = 1000 mm --&gt; (1000 mm)/(2.667 mm/tick)= ~374 ticks]. If we take the amount of time for the lift, 1.33 seconds, and divide by the number of ticks, 374, we will get to an average length of time between the ticks of, (1.33 seconds)/(374 ticks)=.00355615 seconds/tick or (if we multiply by 1,000,000 microseconds/second) about ~3556 microseconds/tick. Now that we know the average dt between ticks lets pick some numbers around that average for a sample transmission - Let's say 3550, 4267, 3000, 3687

If we apply the above compression the data transmission would look like this...
<p style="text-align: center;"><strong><span style="color: #99cc00;">***START TRANSMISSION***</span></strong></p>
<p style="text-align: center;"><strong><span style="color: #ffcc00;">MESSAGE 1 : <span style="color: #ff6600;">3550.4267</span></span></strong></p>
<p style="text-align: center;"><strong><span style="color: #ffcc00;">MESSAGE 2 : <span style="color: #ff6600;">3000.3687</span></span></strong></p>
<p style="text-align: center;"><strong><span style="color: #99cc00;">***END TRANSMISSION***</span></strong></p>
This all seems great until we consider what might happen for a lift with an average velocity of .25 m/s with a 1 meter ROM. If we do the same math as above we find  (1 meter)/(.25 meter/second)=4 seconds --&gt; (4 seconds)/(374 ticks)= ~.01069519 seconds/tick or roughly 10,695 microseconds/tick. Now let's pick some numbers around this average time - Let's say 11,212, 10501, 9,632, 10729. However, there's a problem. Now that we have 5 digit numbers, we wouldn't be able to fit it into the above compression method as there are only 8 placeholders for digits and two 5 digit numbers would require 10 placeholders. What to do? Well, we can finally get to the whole purpose of this section,  the "precision of the compressed value".

While these 10 digits of precision are necessary for the device to do its job correctly (as in the number of digits in 4,294,967,296), we may be perfectly fine in shaving the last digit of precision - as in the difference to us of 525,967,283 microseconds vs 525,967,280 microseconds is not very much - we're literally talking about a rounding error there of 3 microseconds or .000003 seconds. For this reason the device will, by default, divide all of the DTs (time between ticks) by "10" (the default "precision of the compressed value") before sending them over. So if we take the above example numbers for the .25 m/s lift - 11212, 10501, 9632, 10727 -and divide them by 10 (and round to the nearest integer) we get values that we can fit into our compression scheme - 1121, 1050, 963, 1073 - Thus the transmission for the .25 m/s lift would look like this...
<p style="text-align: center;"><strong><span style="color: #99cc00;">***START TRANSMISSION***</span></strong></p>
<p style="text-align: center;"><strong><span style="color: #ffcc00;">MESSAGE 1 : <span style="color: #ff6600;">1121.1050</span></span></strong></p>
<p style="text-align: center;"><strong><span style="color: #ffcc00;">MESSAGE 2 : <span style="color: #ff6600;">0963.1073</span></span></strong></p>
<p style="text-align: center;"><strong><span style="color: #99cc00;">***END TRANSMISSION***</span></strong></p>
If we now apply this principle of "precision of the compressed value" to the .75 m/s lift we see that it would actually be sent over like this...
<p style="text-align: center;"><strong><span style="color: #99cc00;">***START TRANSMISSION***</span></strong></p>
<p style="text-align: center;"><strong><span style="color: #ffcc00;">MESSAGE 1 : <span style="color: #ff6600;">0355.0427</span></span></strong></p>
<p style="text-align: center;"><strong><span style="color: #ffcc00;">MESSAGE 2 : <span style="color: #ff6600;">0300.0369</span></span></strong></p>
<p style="text-align: center;"><strong><span style="color: #99cc00;">***END TRANSMISSION***</span></strong></p>
So what's the trade off here? In order to, by default, allow some of the slowest lifts to fit into the compression method we have to round the last digit of the time. This means that for very fast lifts, with very small DTs, we lose some precision. But the good thing is that if you want that last digit of precision, you can have it, just set the "precision of the compressed value" to 1 and the full microsecond number will come over. In any scenario there exists the possibility of generating a number with over 4 digits, even after you apply the "precision of the compressed value" divider - in that case the number is sent over by itself.

So, for one final example - if we want to send the following values... 1963, 1938, 19381, 39103, 739173, 9381, 1912...the transmission would look like this...
<p style="text-align: center;"><strong><span style="color: #99cc00;">***START TRANSMISSION***</span></strong></p>
<p style="text-align: center;"><strong><span style="color: #ffcc00;">MESSAGE 1 : <span style="color: #ff6600;">1963.1938</span></span></strong></p>
<p style="text-align: center;"><strong><span style="color: #ffcc00;">MESSAGE 2 : <span style="color: #ff6600;">00019381</span></span></strong></p>
<p style="text-align: center;"><strong><span style="color: #ffcc00;">MESSAGE 3 : <span style="color: #ff6600;">0039103</span></span></strong></p>
<p style="text-align: center;"><strong><span style="color: #ffcc00;">MESSAGE 4 : <span style="color: #ff6600;">00739173</span></span></strong></p>
<p style="text-align: center;"><strong><span style="color: #ffcc00;">MESSAGE 5 : <span style="color: #ff6600;">9381.1912</span></span></strong></p>
<p style="text-align: center;"><strong><span style="color: #99cc00;">***END TRANSMISSION***</span></strong></p>
</blockquote>
<h4>-<span class="match">9876</span></h4>
<blockquote>This is a unique number sequence to signify that the "Compressed Bulk Data" transmission will now begin</blockquote>
<h4>**"COMPRESSED" BULK DATA**</h4>
<blockquote>This is the compressed bulk data - this will be a snapshot of some or all of the DTs between ticks - see [http://squatsandscience.com/wikibarbell/index.php?title=V1.0#Precision_of_Compressed_Values Precision of Compressed Values] for more details. Although this is written as "11." this section could be anywhere from 1 message long to hundreds if not 1000+ messages depending on the settings of the user.</blockquote>
<h4>-6789</h4>
<blockquote>This is a unique number sequence to signify that the "Compressed Bulk Data" transmission has completed</blockquote>
<h4>Battery charge</h4>
<blockquote>This will send the battery charge of the device to the phone to keep tabs on the device.</blockquote>

<hr />

<h3>(Phone --&gt; OpenBarbell)</h3>
<span style="color: #ff0000;">Note - All transmissions to the OpenBarbell must be done in HEX format - since we don't normally think in base16 here's a helpful site to convert DECIMAL notation (base10 - what you would interact with on a daily basis) into the proper format (HEX) to send http://www.binaryhexconverter.com/decimal-to-hex-converter

<hr />

<h4>Minimum Rep Threshold (01 XX)</h4>
<span style="color: #993300;">Interaction: </span><span style="color: #ff0000;">01</span> <span style="color: #800080;">XX</span> where <span style="color: #800080;">XX = The "minimum rep threshold", in mm, in HEX notation</span>

<span style="color: #008000;">Explanation: </span>The minimum rep threshold is the minimum distance, in mm, that will be counted as a valid ROM.

<span style="color: #ff6600;">Range:</span> <span style="color: #800080;">XX</span> can range from 00 (0 mm) to FF (255 mm)

<span style="color: #ff00ff;">Default Value:</span> 150 mm

<span style="color: #0000ff;">Example Transmissions: </span>
<ul>
	<li><span style="color: #ff0000;">01</span> <span style="color: #993366;">00</span> =&gt;<span style="color: #ff0000;"> (Minimum Rep Threshold)</span> <span style="color: #800080;">(00 in Hex = 0 in Decimal ==&gt; 0 mm)</span>
<ul>
	<li>In this example we have set the Minimum Rep Threshold to "0 mm" which will count any ROM as a valid rep as any rep will have a ROM greater than 0 mm</li>
</ul>
</li>
	<li><span style="color: #ff0000;">01</span> <span style="color: #993366;">64</span> =&gt;<span style="color: #ff0000;"> (Minimum Rep Threshold)</span> <span style="color: #800080;">(64 in Hex = 100 in Decimal ==&gt; 100 mm)</span>
<ul>
	<li>In this example we have set the Minimum Rep Threshold to "100 mm" which will not allow any rep with a ROM less than 100 mm to be counted as a valid rep</li>
</ul>
</li>
	<li><span style="color: #ff0000;">01</span> <span style="color: #993366;">C8</span> =&gt;<span style="color: #ff0000;"> (Minimum Rep Threshold)</span> <span style="color: #800080;">(C8 in Hex = 200 in Decimal ==&gt; 200 mm)</span>
<ul>
	<li>In this example we have set the Minimum Rep Threshold to "200 mm" which will not allow any rep with a ROM less than 200 mm to be counted as a valid rep</li>
</ul>
</li>
</ul>

<hr />

<h4>Power/Olympic Mode Select (02 XX)</h4>
<span style="color: #993300;">Interaction: </span> <span style="color: #ff0000;">02</span> <span style="color: #800080;">XX</span> where <span style="color: #800080;">XX = "Mode Select" in HEX notation</span>

<span style="color: #008000;">Explanation: </span>Use this function to switch between Power Mode and Olympic Mode. In order to switch between the two modes the full range of 00 to FF is divided into two sections.

<span style="color: #993300;"><span style="color: #ff6600;">Range:</span></span>
<blockquote>Power Mode - <span style="color: #800080;">XX</span> can range from 00 (0) to 09 (9)

Olympic Mode - <span style="color: #800080;">XX</span> can range from 0A (10) to FF (255)</blockquote>
<span style="color: #ff00ff;">Default Value:</span> n/a

<span style="color: #0000ff;">Example Transmissions: </span>
<ul>
	<li><span style="color: #ff0000;">02</span> <span style="color: #993366;">00</span> =&gt;<span style="color: #ff0000;"> (Power/Olympic Mode Select)</span> <span style="color: #800080;">(00 in Hex = 0 in Decimal ==&gt; Power Mode)</span>
<ul>
	<li>In this example we sent over a value of 00 (HEX) or 0 (DEC) which falls in the range of 0-9, thus we have selected Power Mode</li>
</ul>
</li>
	<li><span style="color: #ff0000;">02</span> <span style="color: #993366;">07</span> =&gt;<span style="color: #ff0000;"> </span><span style="color: #ff0000;">(Power/Olympic Mode Select)</span> <span style="color: #800080;">(07 in Hex = 7 in Decimal ==&gt; Power Mode)</span>
<ul>
	<li>In this example we sent over a value of 07 (HEX) or 7 (DEC) which falls in the range of 0-9, thus we have selected Power Mode</li>
</ul>
</li>
	<li><span style="color: #ff0000;">02</span> <span style="color: #993366;">0A</span> =&gt;<span style="color: #ff0000;"> </span><span style="color: #ff0000;">(Power/Olympic Mode Select)</span> <span style="color: #800080;">(0A in Hex = 10 in Decimal ==&gt; Olympic Mode)</span>
<ul>
	<li>In this example we sent over a value of 0A (HEX) or 10 (DEC) which falls in the range of 10-255, thus we have selected Olympic Mode</li>
</ul>
</li>
	<li><span style="color: #ff0000;">02</span> <span style="color: #993366;">AC</span> =&gt;<span style="color: #ff0000;"> </span><span style="color: #ff0000;">(Power/Olympic Mode Select)</span> <span style="color: #800080;">(AC in Hex = 172 in Decimal ==&gt; Olympic Mode)</span>
<ul>
	<li>In this example we sent over a value of AC (HEX) or 172 (DEC) which falls in the range of 10-255, thus we have selected Olympic Mode</li>
</ul>
</li>
</ul>

<hr />

<h4>Low Pass Filter Frequency (04 XX)</h4>
<span style="color: #993300;">Interaction: </span><span style="color: #ff0000;">04</span> <span style="color: #800080;">XX</span> where <span style="color: #800080;">XX = Low Pass "Filter Frequency", in hertz, in HEX notation</span>

<span style="color: #008000;">Explanation: </span>In order to work with some of the mechanical properties of the device it is necessary to apply a low pass filter for accurate peak velocity values. Read more about this filter here: http://playground.arduino.cc/Code/Filters

<span style="color: #ff6600;">Range:</span> <span style="color: #800080;">XX</span> can range from 00 (0 hz) to FF (255 hz)

<span style="color: #ff00ff;">Default Value:</span> 10 hz

<span style="color: #0000ff;">Example Transmissions: </span>
<ul>
	<li><span style="color: #ff0000;">04</span> <span style="color: #993366;">00</span> =&gt;<span style="color: #ff0000;"> (Low Pass Filter Frequency)</span> <span style="color: #800080;">(00 in Hex = 0 in Decimal ==&gt; 0 hz)</span>
<ul>
	<li>In this example we sent over a value of 00 (HEX) or 0 (DEC), this will set the filter frequency to 0 hz</li>
</ul>
</li>
	<li><span style="color: #ff0000;">04</span> <span style="color: #993366;">0A</span> =&gt;<span style="color: #ff0000;"> </span><span style="color: #ff0000;">(Low Pass Filter Frequency)</span> <span style="color: #800080;">(0A in Hex = 10 in Decimal ==&gt; 10 hz (default value))</span>
<ul>
	<li>In this example we sent over a value of 0A (HEX) or 10 (DEC), this will set the filter frequency to 10 hz (the default value)</li>
</ul>
</li>
	<li><span style="color: #ff0000;">04</span> <span style="color: #993366;">AC</span> =&gt; <span style="color: #ff0000;">(Low Pass Filter Frequency)</span> <span style="color: #800080;">(AC in Hex = 172 in Decimal ==&gt; 172 hz)</span>
<ul>
	<li>In this example we sent over a value of AC (HEX) or 172 (DEC), this will set the filter frequency to 172 hz</li>
</ul>
</li>
</ul>

<hr />

<h4>Compressed Transmission Settings (08 XX)</h4>
<span style="color: #993300;">Interaction: </span><span style="color: #ff0000;">08</span> <span style="color: #800080;">XX</span> where <span style="color: #800080;">XX = is a value in HEX notation that can either change the precision of the compressed values or the compression ratio
</span>

<span style="color: #008000;">Explanation: <span style="color: #000000;">In order to compress the data coming from the OpenBarbell there are two compression schemes. The first is to send only a certain ratio of the collected data (as in one out of every 5 or one out of every 10 pieces of data collected) while the second is round the values to one decimal place and remove the trailing zero (as in "12237" rounds to "12240" and is sent over as "1224"... this reduces the overall size of the data being sent over). When setting the RATIO the value sent is put over 1 (as in the ratio becomes 1/XX). When setting the PRECISION there are only two settings - rounding or full precision. Sending <span style="color: #ff0000;">08</span> <span style="color: #993366;">FE</span> will allow the rounding of the sent values to 1 decimal place while sending <span style="color: #008000;"><span style="color: #000000;"><span style="color: #ff0000;">08</span> <span style="color: #993366;">FF</span></span></span> will force full precision values to be sent. See the section above entitled [[Precision of Compressed Values]] for more detail.

<span style="color: #ff6600;">Range: </span>

<span style="color: #800080;">XX</span> can range from 01 (1) to FD (253) to change the <strong>RATIO OF SENT VALUES</strong>

<span style="color: #800080;">XX</span> can either be FE (254) or FF (255) to change the <strong>PRECISION OF THE VALUES</strong>

<span style="color: #ff00ff;">Default Value:</span>

<strong>RATIO</strong> of sent values: <strong>5</strong> (This results in 1/5 of the values collected being sent)

<strong>PRECISION</strong> of sent values: <strong>FE</strong> (Rounded)

<span style="color: #0000ff;">Example Transmissions: </span>
<ul>
	<li><span style="color: #ff0000;">08</span> <span style="color: #993366;">01</span> =&gt;<span style="color: #ff0000;"> (Compressed Transmission Setting) </span><span style="color: #800080;">(01 in Hex = 1 in Decimal ==&gt; Ratio of 1/1)</span>
<ul>
	<li>In this example we sent over a value of 01 (HEX) or 1 (DEC). Because 1 (DEC) is in the range of 1 to 253, this value will adjust the <strong>RATIO</strong> of sent values. A value of 1 in this case will make the ratio 1/<strong>1</strong>, or will force all values to be sent via Bluetooth.</li>
</ul>
</li>
	<li><span style="color: #ff0000;">08</span> <span style="color: #993366;">05</span> =&gt; <span style="color: #800080;"><span style="color: #ff0000;">(Compressed Transmission Setting) </span>(05 in Hex = 5 in Decimal ==&gt; Ratio of 1/5 (default value))</span>
<ul>
	<li>In this example we sent over a value of 05 (HEX) or 5 (DEC). Because 5 (DEC) is in the range of 1 to 253, this value will adjust the <strong>RATIO</strong> of sent values. A value of 5 in this case will make the ratio 1/<strong>5</strong>, or will only allow one out of every <strong>five</strong> values to be sent via Bluetooth.</li>
</ul>
</li>
	<li><span style="color: #ff0000;">08</span> <span style="color: #993366;">64</span> =&gt; <span style="color: #ff0000;">(Compressed Transmission Setting) </span><span style="color: #800080;">(64 in Hex = 100 in Decimal ==&gt; Ratio of 1/100)</span>
<ul>
	<li>In this example we sent over a value of 64 (HEX) or 100 (DEC). Because 100 (DEC) is in the range of 1 to 253, this value will adjust the <strong>RATIO</strong> of sent values. A value of 100 in this case will make the ratio 1/<strong>100</strong>, or will only allow one out of every <strong>hundred</strong> values to be sent via Bluetooth.</li>
</ul>
</li>
	<li><span style="color: #ff0000;">08</span> <span style="color: #993366;">FE</span> =&gt; <span style="color: #ff0000;">(Compressed Transmission Setting) </span><span style="color: #800080;">(FE in Hex = 254 in Decimal ==&gt; Rounded Values)</span>
<ul>
	<li>In this example we sent over a value of FE (HEX) or 254 (DEC). Because 254 (DEC) is in the range of 254 to 255, this value will adjust the <strong>PRECISION</strong> of sent values. A value of 254 in this case will send over the default precision where the values will be rounded to the tens place and the trailing zero removed.</li>
</ul>
</li>
	<li><span style="color: #ff0000;">08</span> <span style="color: #993366;">FF</span> =&gt; <span style="color: #ff0000;">(Compressed Transmission Setting) </span><span style="color: #800080;">(FF in Hex = 255 in Decimal ==&gt; Full Precision)</span>
<ul>
	<li>In this example we sent over a value of FF (HEX) or 255 (DEC). Because 255 (DEC) is in the range of 254 to 255, this value will adjust the <strong>PRECISION</strong> of sent values. A value of 255 in this case will send over the full precision of the collected values with no rounding.</li>
</ul>
</li>
</ul>

<hr />

<h4> OLED Back Light Timeout (10 XX)</h4>
<span style="color: #993300;">Interaction: </span><span style="color: #ff0000;">10</span> <span style="color: #800080;">XX</span> where <span style="color: #800080;">XX = "OLED Back Light Timeout", in seconds, in HEX notation</span>

<span style="color: #008000;">Explanation: <span style="color: #000000;">The OLED screen on the device is back lit to aid in viewing the display. This adjustment allows one to modify the time that the screen stays on before timing out. </span></span>

<span style="color: #ff6600;">Range: </span><span style="color: #800080;">XX</span> can range from 00 (0 seconds) to FF (255 seconds)

<span style="color: #ff00ff;">Default Value:</span> 10 seconds

<span style="color: #0000ff;">Example Transmissions: </span>
<ul>
	<li><span style="color: #ff0000;">10</span> <span style="color: #993366;">00</span> =&gt;<span style="color: #ff0000;"> (OLED Back Light Timeout)</span> <span style="color: #800080;">(00 in Hex = 0 in Decimal ==&gt; 0 Seconds)</span>
<ul>
	<li>In this example we sent over a value of 00 (HEX) or 0 (DEC), this will set the back light timer to 0 seconds which will effectively mean that they screen no longer turns on - This may be helpful to conserve battery life when Bluetooth is being used.</li>
</ul>
</li>
	<li><span style="color: #ff0000;">10</span> <span style="color: #993366;">0A</span> =&gt; <span style="color: #ff0000;">(</span><span style="color: #ff0000;">OLED Back Light Timeout) </span><span style="color: #800080;">(0A in Hex = 10 in Decimal ==&gt; 10 Seconds (default value))</span>
<ul>
	<li>In this example we sent over a value of 0A (HEX) or 10 (DEC), this will set the back light timer to 10 seconds (the default value)</li>
</ul>
</li>
	<li><span style="color: #ff0000;">10</span> <span style="color: #993366;">64</span> =&gt; <span style="color: #ff0000;">(</span><span style="color: #ff0000;">OLED Back Light Timeout)</span> <span style="color: #800080;">(64 in Hex = 100 in Decimal ==&gt; 100 Seconds)</span>
<ul>
	<li>In this example we sent over a value of 64 (HEX) or 100 (DEC), this will set the back light timer to 100 seconds (or 1 minute and 40 seconds)</li>
</ul>
</li>
</ul>

<hr />

<h4> Status Check (40 XX)</h4>
<span style="color: #993300;">Interaction: </span><span style="color: #ff0000;">40</span> <span style="color: #800080;">XX</span>

<span style="color: #008000;">Explanation: <span style="color: #000000;">Regardless of the value of XX, this will initiate a status check that can be called at any time to check several important values including a verification of set values from some of the other commands from the phone to the OpenBarbell. The readout from this status check should read as follows:</span></span>
<blockquote>
<ol>
	<li>Ratio of Values Sent</li>
	<li>Precision of Values Sent</li>
	<li>Slowest Instantaneous Velocity</li>
	<li>OLED Back Light Timeout</li>
	<li>Minimum Rep Threshold</li>
	<li>Tic Length</li>
	<li>Battery Charge</li>
	<li>Unit Number</li>
</ol>
</blockquote>
<span style="color: #ff6600;">Range: </span><span style="color: #800080;">XX</span> can range from 00 to FF

<span style="color: #ff00ff;">Default Value:</span> n/a

<span style="color: #0000ff;">Example Transmissions: </span>
<ul>
	<li><span style="color: #ff0000;">40</span> <span style="color: #993366;">00</span> =&gt;<span style="color: #ff0000;"> (Status Check)</span> <span style="color: #800080;">(00 in Hex = 0 in Decimal)</span>
<ul>
	<li>In this case the status messages will be read back</li>
</ul>
</li>
	<li><span style="color: #ff0000;">40</span> <span style="color: #993366;">0A</span> =&gt; <span style="color: #ff0000;">(Status Check) </span><span style="color: #800080;">(0A in Hex = 10 in Decimal)</span>
<ul>
	<li>In this case the status messages will be read back</li>
</ul>
</li>
	<li><span style="color: #ff0000;">40</span> <span style="color: #993366;">64</span> =&gt; <span style="color: #ff0000;">(Status Check) </span><span style="color: #800080;">(64 in Hex = 100 in Decimal)</span>
<ul>
	<li>In this case the status messages will be read back</li>
</ul>
</li>
</ul>

<hr />

<h4> Slowest Instantaneous Velocity</h4>
<span style="color: #993300;">Interaction: </span><span style="color: #ff0000;">80</span> <span style="color: #800080;">YY<span style="color: #000000;"> where</span> YY is a code with reference table below
</span>

<span style="color: #008000;">Explanation: </span>The slowest instantaneous velocity is set by the maximum allowable time (in microseconds) between "ticks" of the encoder. The slowest instantaneous velocity can be set any where from ~6.15E-08 m/s to ~.003 m/s or you can disable this filter (and all any instantaneous velocity) by sending a value of FF. See below for more information.

<span style="color: #ff6600;">Range: </span><span style="color: #800080;">YY</span> can range from 00 (6.15371E-08 m/s) to FF (0 m/s)

<span style="color: #ff00ff;">Default Value:<span style="color: #000000;"> .01 m/s</span></span>

<span style="color: #0000ff;">Example Transmissions: </span>
<ul>
	<li><span style="color: #ff0000;">80</span> <span style="color: #993366;">00</span> =&gt;<span style="color: #ff0000;"> (Slowest Instantaneous Velocity)</span> <span style="color: #800080;">(00 in Hex = 0 in Decimal)</span>
<ul>
	<li>See below for more information. The slowest instantaneous velocity will be set to 6.15371E-08 m/s</li>
</ul>
</li>
	<li><span style="color: #ff0000;">80</span> <span style="color: #993366;">0A</span> =&gt; <span style="color: #ff0000;">(Status Check) </span><span style="color: #800080;">(0A in Hex = 10 in Decimal)</span>
<ul>
	<li>See below for more information. The slowest instantaneous velocity will be set to 6.15371E-07 m/s</li>
</ul>
</li>
	<li><span style="color: #ff0000;">80</span> <span style="color: #993366;">64</span> =&gt; <span style="color: #ff0000;">(Status Check) </span><span style="color: #800080;">(64 in Hex = 100 in Decimal)</span>
<ul>
	<li>See below for more information. The slowest instantaneous velocity will be set to 0.001218435 m/s</li>
</ul>
</li>
	<li><span style="color: #ff0000;">80</span> <span style="color: #993366;">FF</span> =&gt; <span style="color: #ff0000;">(Status Check) </span><span style="color: #800080;">(FF in Hex = 255 in Decimal)</span>
<ul>
	<li>See below for more information. A value of FF will disable this filter and allow any instantaneous velocity.</li>
</ul>
</li>
</ul>
<strong>Further Explanation</strong>

In version 1.08 the default for the slowest instantaneous velocity is ~0.01 m/s however you can make that much, much slower (any where from ~6.15E-08 m/s to ~.003 m/s). Refer to the table below to see the corresponding number to send to get the desired slowest instantaneous velocity. Keep in mind that the chart below displays values in DECIMAL notation however all values MUST BE SENT IN HEXADECIMAL notation.

<img src="http://squatsandscience.com/wp-content/uploads/2016/01/SlowestInstVelocityFull.jpg" height="498" width="732"> 

<img src="http://squatsandscience.com/wp-content/uploads/2016/01/SlowestInstVelocityLower.jpg" height="498" width="732"> 

<h5> Full Table </h5>
For a full table of values to send to the device for a given velocity see [[SlowestInstVelocity Table]]

