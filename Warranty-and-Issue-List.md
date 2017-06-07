<h2> Setup At The Gym </h2>


<h2> Warranty </h2>

The Squats and Science OpenBarbell is unlike most consumer devices available for purchase. It was made by a couple engineers who were fed up with the lack of accessibility for advanced training tools and decided to solve the problem themselves. That meant making something that works quickly and at low cost. Although we would love to continue to support our devices as long as you own them, we will only be making these in small batches and therefore unable to replace parts, dedicate a service team or absorb the costs of return shipping. We will stand by our product up to 14 days after receipt of the device, after which you can contact us for further support inquiries.

OpenBarbell, like the name suggests, is also totally open source and Arduino compatible. Normal warranties prevent users from hacking their devices, but we encourage it. We do not wish to preclude you from modifying your device and we hope you have the ingenuity to create functionality that the community can take advantage of. We cannot however fix issues that arise from the modification or alteration of OpenBarbell, and we are not liable for repairs for said issues.

That being said, we do plan on helping our owners wherever we can. Any questions you have about your device can (or may already) be answered in the [http://squatsandscience.com/forums/forum/openbarbell-buildlog/owners/ OpenBarbell Owners Forum] . If the forum doesn’t help and you’re feeling frustrated you can also send an email to the dedicated account rep1support@squatsandscience.com. This service will never expire and as long as we have fingers (and money to pay for hosting) we will be replying to your forum posts.

<h2> Issue List </h2>


This is an evolving known bug list that will likely increase over the next few weeks and month. We cannot find or fix every issue in our firmware and hardware before it's sent out, but we did our best to make sure they were all identified and the serious issues were addressed.
<h3>Peak velocity does not give accurate readings above 2.0 m/s</h3>
<ul>
	<li>Each displacement reading is put through a filter to reduce erroneous values due to encoder imbalances, indoor lighting effecting our optical sensors, inconsistent spring tension, string slack, etc. This filter helps us eliminate bad values but also dampens our good values. If you achieve a maximum instantaneous velocity above 2.0 m/s the display will read "MAX". We understand this limitation for very fast lifts, including Olympic lifts like the snatch and clean &amp; jerk, and we are working hard to introduce a high accuracy mode in the phone app to be released in Spring of 2016.</li>
</ul>
<h3>OpenBarbell does not function as expected when plugged into power</h3>
<ul>
	<li>In order to keep this device as open source as possible we wanted to make sure that you can reprogram the device at will - in order to do this we had to "share" some of the functionality across different hardware. For this reason the USB is not only used to charge the device but also allows reprogramming over FTDI via a USB MicroB Plug Breakout board. For reasons we'd love to discuss with you in depth if you'd like, the USB connection interferes with the button presses. While it is a minor inconvenience we think the ability to hack the device makes up for it!</li>
</ul>
<h3>Switching between Power and Olympic modes can show a 0.00 velocity rep</h3>
<ul>
	<li>This is because the displayed rep is changed after two seconds in order to refresh the screen, so it doesn't appear to be stuck on the 'Power' or 'Olympic' mode. Fixing this bug would have required the introduction of a more sophisticated state machine to run our display, which would have elongated our release schedule. This bug does not effect performance.</li>
</ul>
<h3>Invert mode can be inhibited by slightly misaligned top screws</h3>
<ul>
	<li>Our optical encoders require a precise position to read tics accurately. When assembled, our devices were tested to work recording tics from a position on the floor, and some units needed to be re-calibrated to work in both directions. If these screws loosen over time it might cause this same issue to arise again.</li>
</ul>
<h3>Kevlar knot can come untied from the string hook</h3>
<ul>
	<li>This happens on rare occasions and was remedied by re-affixing each unit to the string hook. If the string comes undone and pulls back into the device, the spindle could un-spin from the spring and lose retractability. If this happens please contact us.</li>
</ul>
<h3>Magnets may be loose and spin in place</h3>
<ul>
	<li>If this is the case for your unit, please do not try to tighten them. Their spinning does not inhibit their ability to magnetically adhere to a surface, and tightening them could interfere with internal component alignment. This issue does not impact performance.</li>
</ul>

<h3>First Timestamp Bug</h3>
<ul>
        <li>A variable named tic_timestamp_last doesn't get cleared between reps when using OpenBarbell V1.0 release code. This causes the very first time measurement of a rep to be huge, but the effect of that is very minimal since it gets filtered out by our low pass filter.</li>
</ul>
<h3>Time Waiting Bug</h3>
<ul>
        <li>We have a function called 'time waiting' that removes velocity readings below a customizable threshold (.01 m/s by default). This is useful because a lift might end very smoothly without changing direction, which is what we use to indicate a rep has finished. We then remove the amount of time spent at the end of your rep. The OpenBarbell V1.0 release code does not also remove the amount of displacement during that time. This usually only accounts for about 3mm of ROM.</li>
</ul>
<h3>0.0 Velocity Bug</h3>
<ul>
        <li>In testing we have very rarely recorded velocities of 0.0 randomly after a long period of use. This has yet to be repeated so we are having a hard time locating the bug. More info will be added here when it's available. </li>
</ul>

<h2> Limitations </h2>
[[#toc|Back to Table of Contents]]

<strong>Limitations:</strong>

There are none! Just kidding, of course there are limitations. OpenBarbell was built to be a low barrier to entry device so people can start taking advantage of velocity based training principles. While we wish we could implement all of the features we have in mind, it wouldn't be feasible for this device. Here are a few things we can't do.

&nbsp;

<strong>Bar Path</strong>

OpenBarbell cannot measure bar path. At the most basic level, it measures the velocity vector of a single point in space in one dimension. As much as we'd like to do some engineering wizardry, there is just no way to figure out where your bar is in space only by pulling out a string. This doesn't mean we can't tell you anything about your form. Our range of motion measurements tell you a lot about your consistency and which reps were higher, lower, tighter and better set-up. Our peak velocity height reading can tell you where you're achieving your fastest speed and you can measure how that changes over time. We think these metrics will be very valuable to your training in the place of absolute bar position.

&nbsp;

<strong>Peak Velocity Over 2 m/s on the Device</strong>

In order to lower costs and make hand assembly in the USA feasible we needed to invent our own optical quadrature encoder. There are companies who focus on that aspect alone for decades and they make wonderful systems. Ours is definitely adequate for its purpose, but there are a few drawbacks. The readings fluctuate a little from one to another, which are averaged out very well with our average velocity calculations. Peak velocity however extracts one reading that is the very fastest, so erroneous spikes can cause a wildly inaccurate reading. To fix this, we put whats called a one pole low pass digital filter on our incoming measurements and this allowed us great accuracy below 1.5 m/s, good accuracy up to 2.0 m/s, and less than consistent peak velocities above that. We made a decision that rather than show you readings we aren't confident about, we will instead display 'MAX' to the screen. A peak velocity above 2.0 m/s is rare in powerlifting so we don't think this will be much of an issue, but Olympic Weightlifting can reach those speeds often. That's why we're implementing much more effective filtering in our upcoming app and a new high precision mode that can unlock some more accuracy from your device.

&nbsp;

<strong>Device Placement</strong>

OpenBarbell must be placed directly below where the bar will be moving in order to achieve accurate and repeatable results. Any angle away from vertical that the string is pulled from the device will reduce the speed your device will read. You don't need to do anything special, just make sure the device is approximately where you expect to be at the end of a walk out, unrack, or break the ground on a deadlift.

&nbsp;

<strong>Bluetooth Transmission</strong>

When our app is launched, it will transmit data in bulk to your device. Since OpenBarbell utilizes the very low power Bluetooth 4.0 LE, our transmission rates cause a delay in the speed at which you can complete reps. To circumvent this issue, we have a high speed mode that sends about 1/5th of the bulk data to your device along with all of the OpenBarbell measurements you see on the OLED screen. What this means is in this mode, your app will be able to do simple graphs and math on your data as well as display the same info on your OpenBarbell screen, but it will not be able to do some more complicated features by default. That's why we've implemented High Precision Mode, where you get every single reading the device captures but it takes anywhere from 1 to 4 seconds to send it all to your device. This mode allows us to do much higher peak velocity readings (see out 2.0 m/s cap above), as well as very high resolution graphing and other features. This will be an option on the app that will activate this mode in the future.

<h2> BOM </h2>
[[#toc|Back to Table of Contents]]
{| class = "wikitable"													
|	Item Number	||	Part Number	||	Description	||	Material	||	Vendor	||	Link	||	QTY.
|-													
|	1	||	Tube Base	||	Exterior Bottom of Unit	||	1/8" Cast Acrylic	||	Custom Component	||	n/a	||	1
|-													
|	2	||	Countersunk Magnet	||	3/8" od x 1/8" thick with countersunk hole for #4 screw	||	NdFeB, Grade N42	||	K&J Magnetics, Inc.	||	http://www.kjmagnetics.com/proddetail.asp?prod=R622CS-S&cat=173	||	4
|-													
|	3	||	CircBase	||	Base of inner tower	||	1/4" Cast Acrylic	||	Custom Component	||	n/a	||	1
|-													
|	4	||	91772A151	||	Pan Head Phillips Machine Screw - 6-32 Thread, 3/4" Length	||	18-8 Stainless Steel	||	McMaster-Carr	||	http://www.mcmaster.com/mv1459975500/#91772A151	||	4
|-													
|	5	||	Battery_Top	||	Battery Cover	||	1/8" Cast Acrylic	||	Custom Component	||	n/a	||	1
|-													
|	6	||	BearingHolder	||	Bearing Walls	||	1/4" Cast Acrylic	||	Custom Component	||	n/a	||	2
|-													
|	7	||	608_Bearing	||	Abec 9 - Size 608 Bearings	||	Titanium/Stainless Steel	||	Amazon	||	http://www.amazon.com/Titanium-Stainless-Sporting-Skateboard-Bearings/dp/B00IZ7LBLW/ref=sr_1_11?ie=UTF8&qid=1460066714&sr=8-11&keywords=608+bearing+abec+9	||	2
|-													
|	8	||	Axle	||	Spring/Spindle Axle	||	1/4" Cast Acrylic	||	Custom Component	||	n/a	||	1
|-													
|	9	||	SpringSpool	||	Tape Measure Spring Spool	||	Injection Molded Plastic	||	Custom Component	||	n/a	||	1
|-													
|	10	||	Spindle_Wall	||	Spindle Wall without Slots for IR encoder	||	1/8" Cast Acrylic	||	Custom Component	||	n/a	||	1
|-													
|	11	||	Spindle_Insert_String	||	Spindle Core with Cutout for String	||	1/4" Cast Acrylic	||	Custom Component	||	n/a	||	1
|-													
|	12	||	Spindle_Insert	||	Spindle Core	||	1/4" Cast Acrylic	||	Custom Component	||	n/a	||	1
|-													
|	13	||	Spindle_Encoder_Wall	||	Spindle Wall with Slots for IR encoder	||	1/8" Cast Acrylic	||	Custom Component	||	n/a	||	1
|-													
|	14	||	91772A114	||	Pan Head Phillips Machine Screw - 4-40 Thread, 7/8" Length	||	18-8 Stainless Steel	||	McMaster-Carr	||	http://www.mcmaster.com/mv1459975500/#91772A114	||	2
|-													
|	15	||	91831A005	||	Nylon-Insert Locknut - 4-40 Thread Size, 1/4" Wide, 9/64" High	||	18-8 Stainless Steel	||	McMaster-Carr	||	http://www.mcmaster.com/mv1459975500/#91831a005/=11vss2j	||	10
|-													
|	16	||	Top_Bearing_Connect	||	Bearing Wall Bridge	||	1/8" Cast Acrylic	||	Custom Component	||	n/a	||	1
|-													
|	17	||	Top_Mount	||	PCB Mount	||	1/8" Cast Acrylic	||	Custom Component	||	n/a	||	1
|-													
|	18	||	91772A110	||	Pan Head Phillips Machine Screw - 4-40 Thread, 1/2" Length	||	18-8 Stainless Steel	||	McMaster-Carr	||	http://www.mcmaster.com/mv1459975500/#91772a110/=11vst2z	||	8
|-													
|	19	||	PCB_Lenoff	||	Assembled PCB	||	FR4 PCB	||	Custom Component	||	n/a	||	1
|-													
|	20	||	Tube	||	Exterior Tube	||	1/8" Cast Acrylic	||	Custom Component	||	n/a	||	1
|-													
|	21	||	Top_Wings	||	Connection between Tube, PCB and Top Cover	||	1/4" Cast Acrylic	||	Custom Component	||	n/a	||	1
|-													
|	22	||	Top_Cover	||	Top Cover to protect PCB	||	1/8" Cast Acrylic	||	Custom Component	||	n/a	||	1
|-													
|	23	||	97975A115	||	Thread Forming Screw for Brittle Plastic - Pan Head, 4-24 Thread, 1/2" Length	||	410 Stainless Steel	||	McMaster-Carr	||	http://www.mcmaster.com/mv1459975500/#97975a115/=11vstf4	||	4
|-													
|	24	||	91831A007	||	Nylon-Insert Locknut - 6-32 Thread Size, 5/16" Wide, 11/64" High	||	18-8 Stainless Steel	||	McMaster-Carr	||	http://www.mcmaster.com/mv1459975500/#91831a007/=11vstwk	||	4
|-													
|	25	||	Switch_Cover	||	Power Switch Cap	||	PLA Plastic	||	Custom Component	||	n/a	||	1
|-													
|	26	||	Battery	||	1000 mAh	||	Polymer Lithium Ion Battery	||	Sparkfun	||	https://www.sparkfun.com/products/339	||	1
|}													


<h2> FCC Notification </h2>
[[#toc|Back to Table of Contents]]

<h3>What is this section even for?</h3>
This section is a heads up to you, the users, and for our friends over at the FCC. The FCC has a monumental task of monitoring and managing a common resource that we all need, the electromagnetic spectrum. In order to make sure that everyone plays nicely in this area, a series of tests and certifications are necessary to ensure that our device won't negatively impact any other device. Below is some information pertinent to those tests as well as some guidelines if unexpected interference occurs.

&nbsp;
<h3>FCC Notification</h3>
Contains FCC ID: UYI25

This device complies with Part 15 of the FCC Rules. Operation is subject to the following two conditions"

(1) This device may not cause harmful interference and

(2) This device must accept any interference received, including interference that may cause undesired operation.

&nbsp;
<h3>More in-depth...</h3>
This equipment has been tested and found to comply with the limits for a class B digital device, pursuant to part 15 of the FCC Rules. These limits are designed to provide reasonable protection against harmful interference in a residential installation. This equipment generates, uses and can radiate radio frequency energy and if not installed and used in accordance with the instructions, may cause harmful interference to radio communications. However, there is no guarantee that interference will not occur in a particular installation. If this equipment does cause harmful interference to radio or television reception, which can be determined by turning the equipment off and on, the user is encouraged to try to correct the interference by one or more of the following measures:

&nbsp;

* Reorient or relocate the receiving antenna.

* Increase the separation between the equipment and receiver.

* Connect the equipment into an outlet on a circuit different from that to which the receiver is connected.

* Consult the dealer or an experienced radio/TV technician for help.

&nbsp;

In order to maintain compliance with FCC regulations, shielded cables must be used with this equipment. Operation with non-approved equipment or unshielded cables is likely to result in interference to radio and TV reception. The user is cautioned that changes and modifications made to the equipment without the approval of manufacturer could void the user's authority to operate this equipment.

<h2> OpenBarbell V1.0 Specs </h2>
[[#toc|Back to Table of Contents]]

OpenBarbell is powered by a Nordic nRF51 series ultra low power SOC. This system is a combination of a 2.4 GHZ Bluetooth transceiver and a low power 32 bit ARM Cortex -M0 core. This package is mounted onto a board developed by RF Digital called the RFduino, which is Arduino compatible and FCC Module Certified for use in consumer electronics.

&nbsp;

MORE COMING SOON.

<h2> What we can do with Velocity Data </h2>
[[#toc|Back to Table of Contents]]

We're working hard on this - Come back soon!



