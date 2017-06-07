<h2> Getting Started </h2>
[[#toc|Back to Table of Contents]]

<h3>Whats in the box...</h3>
1. One official Squats &amp; Science OpenBarbell unit

<img src="http://squatsandscience.com/wp-content/uploads/2015/07/OpenBarbell_V1_Announce_dark.png" height="169" width="300"> 

<img src="" height="" width="X"> 

2. One MicroUSB cable for charging ONLY (you can pair it with your cellphone charger)

<img src="http://squatsandscience.com/wp-content/uploads/2016/03/20160303_112948.jpg" height="169" width="300"> 


3. A thank you letter from us, including the unit number of your specific device.

<img src="http://squatsandscience.com/wp-content/uploads/2016/03/20160303_113506.jpg" height="169" width="300"> 

4. One lanyard for mounting onto the bar

<img src="http://squatsandscience.com/wp-content/uploads/2016/03/20160303_112929.jpg" height="169" width="300"> 

5. The hopes and dreams of two guys who just want you to be a better you.
<h3>What next...</h3>
<ol>
	<li>Read our care instructions! It's imperative that you treat your OpenBarbell the way you'd like it to treat you. There's information about safe OpenBarbell placement during your workout, transporting your device, battery management, device maintenance, etc.</li>
	<li>Using your device:
<ul>
	<li>Using your device is simple. As you can see in the instruction card included with the device, all you need to do is turn it on, anchor it to a plate or rack, attach it to the bar, and lift!</li>
</ul>
</li>
</ol>
<img src="http://squatsandscience.com/wp-content/uploads/2016/03/final-final-instructions.png" height="418" width="512"> 

<h3>Begin Set...</h3>
<img src="http://squatsandscience.com/wp-content/uploads/2016/03/IMG_7487.jpg" height="203" width="300"> 

On the begin set screen, you can see the rep number you're on in the top left (it will always be Rep#: 1 on the Begin Set screen), the time since your last rep in the top middle, and the percentage of battery remaining in the top right. This is called the System Tray and will almost always be present for your device.

<img src="http://squatsandscience.com/wp-content/uploads/2016/03/IMG_7488.jpg" height="195" width="300"> 

After you complete your first rep, you'll default to the Power Mode (more on that in a second). The power mode displays the System Tray at the top, Average Velocity for that rep nice an big in the center, Peak Velocity at the bottom left and Range of Motion of the rep on the bottom right. As you can see, the rest timer at the top center resets after each rep is performed.
<h3>Olympic Mode</h3>
<img src="http://squatsandscience.com/wp-content/uploads/2016/03/IMG_7492.jpg" height="175" width="300"> 

If you'd like to switch to a different data set more suited towards Olympic Weightlifting, press and hold one of the buttons for three seconds to switch over.

<img src="http://squatsandscience.com/wp-content/uploads/2016/03/IMG_7490.jpg" height="176" width="300"> 

As you can see in this mode, Peak Velocity is displayed prominently in the center of the screen, with the duration of the lift at the bottom left, and the spot at which you achieved your peak velocity for that lift in the bottom right. You can switch from Power Mode to Olympic Mode by holding either button for three seconds, and it will display the same rep data during each mode, for a total of five metrics for each lift.

<img src="http://squatsandscience.com/wp-content/uploads/2016/03/IMG_7493.jpg" height="177" width="300"> 

Holding down a button for three more seconds returns you to Power Mode.
<h3>Invert Mode</h3>
<img src="http://squatsandscience.com/wp-content/uploads/2016/03/IMG_7494.jpg" height="180" width="300"> 

Holding down both buttons for three seconds will send you into Invert Mode. Invert Mode is used if you would like to mount your device up-side down above your exercise implement. This essentially tells the device to pay attention to the opposite direction, since while inverted we care about the velocity coming <em>towards </em>the device, instead of away. <a href="http://squatsandscience.com/wikibarbell/openbarbell-wiki/openbarbell-v1-0/care-instructions/">PLEASE READ OUR CARE INSTRUCTIONS BEFORE USING YOUR DEVICE WHILE INVERTED</a>.

<img src="http://squatsandscience.com/wp-content/uploads/2016/03/IMG_7496.jpg" height="171" width="300"> 

Invert mode displays the same data as non-inverted mode, but you can now accomplish reps with the device above you.

<img src="http://squatsandscience.com/wp-content/uploads/2016/03/IMG_7497.jpg" height="177" width="300"> 

Another three second hold turns off Invert Mode.
<h3>Deleting Past Set</h3>
<img src="http://squatsandscience.com/wp-content/uploads/2016/03/IMG_7489.jpg" height="181" width="300"> 

Tapping the right button until you reach the end of your set will display the 'Delete Past Set' screen. If you chose to tap the right button once more, you will remove all previous rep data from device memory. Tapping the left button will preserve your rep data.

<h2> Interacting with the Device </h2>
[[#toc|Back to Table of Contents]]

On the hardware side, OpenBarbell has two input buttons that you can use to toggle between reps, reset rep memory, wake the screen, switch between Power Mode and Olympic Mode, and invert the device. It also has a power switch for (obviously) turning on and off power supply, a MicroUSB port for charging and uploading firmware, an OLED display for displaying device functionality to the user, and a string/string hook for measuring barbell velocity.

&nbsp;

<img src="http://squatsandscience.com/wp-content/uploads/2016/03/Input.png" height="576" width="1024"> 


&nbsp;

See screen shots of the UI in the [http://squatsandscience.com/wikibarbell/index.php?title=V1.0#Getting_Started Getting Started] section.

&nbsp;

<h2> Interpreting the LEDs </h2>
[[#toc|Back to Table of Contents]]

At rest, the green LED indicates the device is on, will blink every 2 seconds to catch your attention if it is inadvertently left on. The purpose of this LED can be modified by playing with our Arduino Code - https://github.com/seminolemuscle/V0.24 - for whatever you'd like.


<img src="http://squatsandscience.com/wp-content/uploads/2016/04/Me0Bnbu-Imgur.gif"> 


The red LED indicates the battery is being charged. When the LED turns off that means your battery is fully charged. If the LED is showing a less bright red than usual, don't worry. That's a bug with the LiPo battery charging chip and can usually be fixed by unplugging your device and plugging it back in. The red LED cannot be changed via firmware as it is connected directly to the LiPo charging chip and not the RFduino microcontroller.

&nbsp;

<img src="http://squatsandscience.com/wp-content/uploads/2016/03/20160303_103906.jpg" height="401" width="712"> 


<h2> Battery Life and Charging </h2>


The Squats and Science OpenBarbell is equipped with a 1000 mAh battery. Let's put that in perspective.

&nbsp;

FitBit Flex: 50 mAh

iPod Nano: 220 mAh

Moto 360 Smartwatch: 300 mAh

iPhone 6S: 1715 mAh

&nbsp;

We wanted to make sure you didn't have to worry about charging another device every day. In preliminary testing we've operated the OpenBarbell for the equivalent of weeks of training sessions, theoretically much more if battery is conserved by shutting the device off between sets. With a standard phone charger, the device can charge from nearly empty to 40%+ in minutes, and can charge completely within about two hours. We are currently testing our battery capacity in terms of actual reps completed and will publish our findings here when they're available.

&nbsp;

<strong>Battery Study Findings:</strong>

The following are results we've found when using a device that has had the battery conditioned (charged and discharged) several times, giving us more consistent results. Each test has been a traditional workout session consisting of about 50-60 total reps over the course of 1.5-2 hours, without a Bluetooth connection and keeping the device on between sets. The results vary depending on the current state of battery charge.

&nbsp;

BATTERY LEVEL/BATTERY DRAIN

93%/10%

86%/11%

54%/6%

31%/2%

13%/7%

&nbsp;

As you can see, there is a general trend where the lower the current battery level is at the beginning of the workout, the longer it seems to last. We're estimating on average a lifter can get 10 uses per month if used in the conditions stated above.

&nbsp;

<strong>Battery Care</strong>

Battery care is essential for any consumer electronics device. We recommend you let your battery experience nearly a full range of its capacity every charging cycle. Let it discharge down to less than 5% and charge it until it is full, rinse and repeat. Try very hard not to let your battery die, as it can impact longevity and the function of its internal circuitry. You can feel free to use your cellphone charger for this device, and we have tested it with chargers that go up to 2.0A supply current (it will charge faster with chargers that have greater supply current).

&nbsp;

If your battery is giving you fluctuating readings, or rapidly reducing after it is unplugged do not worry. The batter fuel gauge chip has a learning period until it figures out your batteries habits, and it can sometimes be tricked by different chargers. It seems there is about a 3 charge cycle learning period until you can get consistent, predictable readings. Even then, there may be sudden drops in readings or it may not drop much at all during the same usage period.

&nbsp;

We've added a blinking LED light to indicate when the device is left on. If you see this blinking light and you intend for your device to be off, it is an indication that you should turn off your device. Although OpenBarbell lasts quite a while, it can discharge a significant amount overnight as it consumes most of its current at rest.

&nbsp;

<h2> Care Instructions </h2>


It's imperative that you care dearly for your brand new Squats &amp; Science OpenBarbell. Your new velocity measuring device is not indestructible, in fact there are several ways you can destroy your brand new strength tool during your workout. Here's our attempt at a comprehensive list of ways you can do just that.

<strong>Dropping weight on your device</strong>

It's very possible to drop a barbell or other implement on your OpenBarbell since it can be located directly below your exercise equipment of choice. OpenBarbell was not designed to live through this event and will surely break into quite a few pieces if this were to happen. To avoid this tragic occurrence, try to place OpenBarbell in a spot under your implement that is not in immediate crushing danger. For a barbell, do not place the unit below the weights themselves, rather to the side where there will be clearance in the case where it is dropped. Please also make sure to keep the device as close to the same position every time you use it, preferably with the string completely vertical (but not directly under the weights!).

&nbsp;
<h3><strong>Crushing the string hook/cutting the kevlar string</strong></h3>
In our tests we were able to both break the nylon string hook as well as cut the kevlar string by pinching it between sharp knurling and a metal rack hook. To ameliorate this occurrence, [https://www.domainracer.com/cheap-web-hosting.php best cheap web hosting] we shipped each unit with a fabric lanyard that can be looped around the bar and hooked onto the device. This way, the string can still be mounted inside the barbell collar for barbell exercise so it does not need to be repeatedly removed between weight changes. If you do not like this mounting configuration and would rather mount it directly onto the bar without the lanyard, we recommend you do so outside of the weights to reduce the chance of wear and tear due to knurling and contact between the bar and rack.
<h3><strong>Transporting OpenBarbell</strong></h3>
OpenBarbell is meant to live in your gym bag, but it isn't a pair of squat shoes or wrist wraps. It should be kept away from heavy items like metal belt clips or wooden shoe soles, and should not be dropped onto the ground from any height without cushioning. A simple solution would be to put it in a side pocket of the gym bag that does not extend to the bottom of the bag, keep it in a dedicated draw string bag inside your gym bag, keep it inside a (dry) knee sleeve, or even toss it in a dedicated sock or coozie.
<h3><strong>Battery maintenance</strong></h3>
Make sure to see our [http://squatsandscience.com/wikibarbell/index.php?title=V1.0#Battery_Life_and_Charging Battery Life and Charging] section of the user manual. To summarize, we recommend not using a MicroUSB charger above 2.0 A supply current. We also do not recommend fully discharging your device, or leaving it on the charger for very elongated periods of time. To condition your battery, make sure to fully charge your device each time and discharge down to about 5% before recharging. Keep OpenBarbell away from temperatures above 110 degrees F or below 32 degrees F for extended periods of time.
<h3><strong>Assembly/Disassembly</strong></h3>
OpenBarbell was designed to be fully serviceable. We understand parts in the device might need care every once in a while, but we cannot guarantee that skills of our customers in assembling and disassembling their device. That is why we cannot support any problems that occur due to our customers fixing their device themselves. Any issues found upon receipt of the device can be fixed by us for free within 14 days of the product arriving at your doorstep. If any disassembly is required after that, please contact us and we will work out an amicable solution to your repair needs.
<h3><strong>Safe magnetic mounting of OpenBarbell</strong></h3>
It is possible to damage OpenBarbell if it is carelessly mounted onto a hard ferromagnetic surface (a metal plate or rack). We recommend gently placing the device down to reduce the odds of a stress fracture in the acrylic housing.

If mounting the device in invert mode, it is very important to make sure it has a very secure mounting spot for all four magnets, and that it is not being pulled by the string at an odd angle as to introduce a lateral force that can remove one side of the device from its mounting position. Unless that is achievable, we do not recommend inverting your device.
<h3><strong>Caring for the Housing</strong></h3>
The exterior and many of the internal parts of the device are made from a cast Acrylic - also known as Plexiglass, Lucite and Acylite. With proper care this device should be able to last for years to come, [https://www.domainracer.com/reseller-hosting.php unlimited reseller hosting] however acrylic is susceptible to scratches and abrasions as well as damage from some chemicals.

Most of the superficial dirt and grime that the OpenBarbell will pick up can be wiped away with a mild solution of soap, water and a rag. This device is by no means water-proof but will withstand a very lightly damp rag (just stay away from the buttons, usb, and switch!). If you want to do some heavier cleaning then we have to take some precautions. The best way to clean cast Acrylic is with products specifically designed for cleaning cast Acrylic such as Novus No. 1 or Brillianize. <strong>It is important to NEVER use cleaning solutions with Ammonia (such as Windex or Formula 409), gasoline, denatured alcohol (paint thinner), carbon tetrachloride, or acetone!</strong> All of these product will cause the Acrylic to Craze with minute cracks.

