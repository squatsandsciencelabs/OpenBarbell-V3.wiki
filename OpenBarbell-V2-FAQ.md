== OpenBarbell Manuals ==

<p>Dive right in to the <a href="#OpenBarbell V2">OpenBarbell V2</a> Manual </p>

<span class="plainlinks">[{{fullurl:V2.0}} <p style="text-align: center;"><img src="http://squatsandscience.com/wp-content/uploads/2016/10/IMG_7664.jpg" width="600" height="360"></p>]</span>

<p><a href="#OpenBarbell V1">OpenBarbell V1</a> Manual </p>

<span class="plainlinks">[{{fullurl:V1.0}} <p style="text-align: center;"><img src="http://squatsandscience.com/wp-content/uploads/2016/02/20160201_183650.jpg" width="600" height="338"></p>]</span>

<p><a href="#OpenBarbell V0.25">OpenBarbell V0.25</a> Manual </p>

<span class="plainlinks">[{{fullurl:V0.25}} <p style="text-align: center;"><img src="http://squatsandscience.com/wp-content/uploads/2015/08/email_image.jpg" width="600" height="291"></p>]</span>

== Getting started ==

Consult the [//meta.wikimedia.org/wiki/Help:Contents User's Guide] for information on using the wiki software.

<h1> OpenBarbell V2 </h1><a name="OpenBarbell V2"></a>
<p style="text-align: center;"><img src="http://squatsandscience.com/wp-content/uploads/2016/10/IMG_7664.jpg" width="960" height="540"></p>

<h1> Under Construction </h1>
<h2> What does OpenBarbell V2 Do? </h2>
[[#toc|Back to Table of Contents]]

OpenBarbell V2 is a low barrier-to-entry Velocity Based Training device. It enables lifters to track the velocity of barbell (or otherwise) exercises to they can do velocity based autoregulation training. This data has been used for decades by high level athletes and has yet to trickle down to the average lifter because of a perceived lack in demand. We disagree with that perspective and are dedicated to supplying athletes in strength sports with the same level of technology that athletes in other sports enjoy.

Each Rev 2 device measures average velocity that has been validated against the best technology in velocity tracking. It also has the ability to display peak velocity, which has been greatly improved in comparison to OpenBarbell V1 and other tether-based velocity measurement systems. It also measures the duration of each lift in seconds, the total range of motion of each lift, and the spot at which you achieve your peak velocity (in %), time between sets, and with the new OpenBarbell App, the potential for much more. With successive firmware and software updates, OpenBarbell will earn more and more features that we will include in this live document.

<h2> Frequently Asked Questions </h2>
[[#toc|Back to Table of Contents]]

<h3>Basic Info</h3>
<blockquote>
<strong>How much does OpenBarbell V2 cost?</strong>

We are trying our best to keep the price low enough to allow the amateur lifter to enjoy the benefits of Velocity Based Training. At the same time, we're balancing unit costs and the amount of time spent on our part designing and assembling small batches of these units. That being said, we are offering OpenBarbell V2 for sale at $249, plus $9.99 for our new Roller Hook (our velcro strap is included). Overall, an order of magnitude less expensive than comparable devices.

<strong>When will OpenBarbell V2 be released?</strong>

OpenBarbell V2 was released for pre-order on our webstore in August 2016. They sold out in under two weeks, raising over $70,000 for the manufacture of the devices and future VBT tool development. A small number of OBV2's will be made available on RogueFitness.com mid-October, with more to follow.

<strong>Does my device have a warranty?</strong>

The Squats and Science OpenBarbell V2 is unlike most consumer devices available for purchase. It was made by a couple engineers who were fed up with the lack of accessibility for advanced training tools and decided to solve the problem themselves. That meant making something that works quickly and at low cost. Although we would love to continue to support our devices as long as you own them, we will only be making these in small batches and therefore unable to replace parts, dedicate a service team or absorb the costs of return shipping. We will however support each and every device when it arrives on your doorstep, and if there are any issues you can ship it back to us to be repaired or we will give you a full refund.

OpenBarbell V2, like the name suggests, is also open source and Arduino compatible. Normal warranties prevent users from hacking their devices, but we encourage it. We do not wish to preclude you from modifying your device and we hope you have the ingenuity to create functionality that the community can take advantage of. We cannot guarantee your hacks will not break OpenBarbell, but if we find upon repair that issues arose via hackery we will have limited ability to repair your device free of charge.

<strong>What does OpenBarbell V2 do?</strong>

Very simply, OpenBarbell V2 measures the position and velocity of an object in one dimension. This capability allows a lifter to utilize VBT (Velocity Based Training) to autoregulate their exercise routine. Autoregulation is a fancy way of saying you use the most current information about how strong you are to determine what you do at the gym that day. This type of training has been shown to be incredibly effective at both executing long term training goals and planning maximum effort attempts in the same day.

<strong>How do you use OpenBarbell V2?</strong>

Coming soon!
</blockquote>
<h3>Technical Questions</h3>
<blockquote>
<strong>I'm getting funky battery readings, is that alright?</strong>

OpenBarbell V2 is made primarily by two engineers. In order to get these devices out in a reasonable amount of time, we decided against doing in-house battery conditioning. What that means is your OpenBarbell needs to learn its battery over the course of the first few charge and discharge cycles. We highly recommend you charge it until full as soon as you get it, and let it discharge until 2-3% without letting it die. You'll notice it has much more consistent battery readings, and will appear to last much longer.

<strong>What are OpenBarbell V2s dimensions?</strong>

80mm (width) x 100mm (height) - Approximately.

<strong>What's under the hood?</strong>

OpenBarbell V2 is powered by a Nordic nRF51 series ultra low power SOC. This system is a combination of a 2.4 GHZ Bluetooth transceiver and a low power 32 bit ARM Cortex -M0 core. This package is mounted onto a board developed by RF Digital called the RFduino, which is Arduino compatible and FCC Module Certified for use in consumer electronics.

<strong>What are the maximum and minimum velocities?</strong>

The following are theoretical numbers from our experimentation. We will likely do further investigation and will post them here.

''Maximum'':

The maximum velocity can be answered in a few different ways. If you wanted to know what the fastest barbell lift is that it can track, the answer is ALL OF THEM! In our testing we haven't been able to approach a skipped reading or measurement with any barbell lift, no matter how strong our subject is an how light the weight is. We can be relatively sure of this because, our velocity code runs in what's called an 'interrupt', which checks the encoder at a rate close to the clock speed (16 MHz, or 16 million times per second). The bottle neck is how fast it can crunch the numbers after the interrupt occurs, and by comparing how many times we get in the interrupt vs. how many times we crunch the numbers, we can tell when reps are missed.

If you want to know how fast you can pull the string out of the device, first I would say please don't do anything you would regret, then I would say we have pulled the string as fast as 5.71 m/s average velocity and 12.62 m/s peak velocity. The fastest lifts I've ever seen are hovering around 2 m/s average velocity. The bottleneck would likely be the mounting point of the spring and the axle, so if you were to attach it to a bottle rocket or an SR-71 Blackbird that's where we're guessing it would fail first. We've tried and failed to do it with any of our humane means.

''Minimum'':

The minimum is a little more straightforward, although a bit mathematically involved. Let's pretend we're coaching the worlds smallest lifter. His bench ROM is incredibly short and he has been training for decades, carefully refining his technique becoming the worlds slowest lifter.

Our hardware calculates velocity approximately every 2.8 mm. Velocity being distance over time, the smallest possible distance you can travel would lead to the slowest possible velocity. Coincidentally, our tiniest lifter in the world has a bench ROM of 2.8 mm.

Our ARM Cortex M-0 processor has a time-based interrupt that is constantly counting upwards in microseconds (millionths of a second). Because of the limitations of a 32 bit unsigned long variable, the number rolls over every 70 minutes and starts counting from 0 again. Since the odds of you starting and ending a rep at that exact time are incredibly slim, we did not write code to fix that fringe case. That means the maximum time we can do one rep would be about 70 minutes. That happens to be the longest attempt our World's tiniest lifter has ever accomplished.

A little bit of math later and we've calculated that the tiniest lifter in the World has maxed out our device at an astonishing 0.0000006667 m/s. That is roughly the equivalent of traveling the distance of one wavelength of red light every second.

<strong>How accurate is OpenBarbell V2?</strong>

There are two metrics that are important when talking about the quality of data you get from OpenBarbell. Those are accuracy, and precision. Accuracy is how close our readings are to real-world velocities, which we discern from lab grade velocity measurement devices. Although accuracy is very important, we often get the argument that precision is even more valuable. A precise device would produce readings that are always consistent with each other, allowing you to compare lifts to those done in the past and future, which is vital for autoregulation.

OpenBarbell V2 is both very precise and incredibly accurate. We have preliminary results from measurements made against the Tendo device, OptoTrak optical position sensing device, precision micrometers and super-high accuracy industrial encoders. Our readings show that we have the capability to reproduce real-world velocities very consistently, with R-values above 0.999 and accuracy hovering around 98-99%. Don't take our word for it. Dr. Mike Zourdos at Florida Atlantic University is currently conducting a validation study on the device with the results to be published later this year, or early next year. We will also publish official results of our own test soon as well.

<strong>How long does OpenBarbell V2 last on a charge?</strong>

With our real-world testing, we are currently estimating that, using your device's energy economically, it can be trained with every day and last about a month. We upgraded the battery from 1000 mAh to 1600 mAh to accomodate bluetooth interation with our mobile app, and expect an even better usable duration. The lifetime of the battery should be great as well, since that is dictated by number of charge cycles and there can be as little as 10 a year!

Please keep in mind, personal use can vary. If you tend to leave your device on between workouts you can kill the battery in a matter of days. If you turn it off between sets it will last much, much longer.

<strong>What's the maximum displacement?</strong>

The maximum string displacement is under 9 ft. In real world scenarios, that means a lifter about 6'6 can do an overhead press with a close grip and only have a few inches to spare. If you're very tall, tread with overhead work carefully in the beginning. If you're doing presses you can mount the device higher off the ground. If you're doing Olympic Lifting you can mount it on a few extra plates until it's just below the bar, and be careful not to run off the platform. If you have a habit of doing that, we will be developing a magnetic attachment that will release if pulled too far. Check our store for that in the future!

<strong>How much resistance does this add to the bar?</strong>

OpenBarbell V2 adds up to 1/3 lb to the bar. That is when pulling hard at close to the extent of the string length. This is consistent with other draw-string based devices.

<strong>How does my device work?</strong>

Coming soon!

<strong>My device is acting weird while plugged in. Is it broken?</strong>

It's perfectly fine! OpenBarbell is chock full of peripherals so we needed to use pins for multiple purposes. Two pins that are grounded while the MicroUSB are plugged in are vital for the devices functionality.

We understand this may be inconvenient, but we've designed it to charge fast and last long, so hopefully it won't be so bad!


