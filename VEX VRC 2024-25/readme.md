# 10E Robot Design Decisions

![Rendered front three-quarter view of the 10E robot](img/render-front-quarter.png)

![Rendered top-rear view showing conveyor and Lady Brown](img/render-top-rear.jpg)

![Rendered rear three-quarter view](img/render-rear-quarter.png)

![Rendered overhead view from the front](img/render-front-overhead.png)

I designed this robot last year for our VRC team’s mid-late season. In the game, we have mobile stakes and fixed stakes we have to put rings onto. Our design revolved around clamping the mobile stakes to the back of the robot, and using a conveyor mechanism to bring the rings to the top and flip the rings onto the stake. For the fixed stakes, we have a separate mechanism that allows the rings to be caught by a pair of arms and flipped forwards onto a fixed stake.

There’s not really a better way to explain the fixed stake scoring without [this video](https://photos.app.goo.gl/HPBsGBnSqkAsmpg6A). The CAD is missing the chain, stake clamp, hang mech, and the intake mount. The chain is missing because Fusion, at the time of designing this, had no way for me to make a chain without manually moving the links into place. The hang and clamp are missing because there’s no real way to calibrate them in Fusion. As for the intake mount, Fusion lost it somewhere in the updates, and I don’t remember how we built it.

Here are the mechanisms I can show you:

### Drivetrain

![Drivetrain CAD with slanted front and rear gussets](img/drivetrain-cad.png)

The drivetrain is what, well, drives the robot. Our goal with this robot was to be fast enough to complete the objectives in the game without taking too many ramming/head-on fights which are pretty much a coin toss. This contrasts with our last robot, which was meant to be slower and had a mechanism to de-score objective rings from the mobile stakes.

![The VRC High Stakes field](img/field-high-stakes.png)

*This is the field, by the way. Blue robots score points by putting blue rings onto the stakes on the walls and on the floor. Red does the same with red rings.*

To that end, we chose a faster output RPM. Output RPM is the main way VEX teams talk about their drive torque, and something around 450 RPM on 3.25 dia wheels is standard speed. Some run 480 on 3.25 for a bit extra. Our robot ran 2.25 inch wheels on 600 RPM, which is the equivalent of 507 RPM on 3.25 inch wheels. As a driver I’m confident with speeds up to 600, but I can’t position well above 500. So we added slanted gussets to both ends of the drive. On the front, this allowed for an error of 9 inches parallel to the front plane to still pick up rings, compared to our old 6 inches. Still a lot, but the extra 6 inches total of error allowed me to get rings that our old robot just wouldn’t have. In the back, it gave the same tolerable error increase, but this time to drive into mobile goals to clamp down. The back gussets also aligned the goal with the edge facing our goal clamp, which could clamp from either the corner or side of the hexagon but preferred the side.

![Side view of the drivetrain showing the boosted front wheel](img/drivetrain-side-boosted-wheel.png)

Another interesting thing about our drive is the boosted front wheel. This was for two reasons. One, if we just ran the default width that comes with 3 2.25 inch wheels on a 1:1 ratio, the drive base would be just 4 inches long, which makes us prone to tipping over. The boosted front wheel, as well as an extra half inch of spacing of the back wheel, makes our drive base double that at 8 inches, which is most of our 13 inch chassis. The second reason to boost the front wheel was it allowed us to run a cross bar under the entirety of our robot. Being able to normalize the width of the drivetrain in the center is really good, because a square drive is the biggest factor in low drive friction. The bar being directly attached to the aluminum is also a great help to squaring the drive.

### Conveyor

![Conveyor CAD with half the robot hidden](img/conveyor-cad.png)

Bear with me here, I had to hide half the robot to get this image

Since there’s going to be a mobile stake clamped at the back, we need some way to get the rings from the ground up to the top of the stake for scoring.

[This](https://www.vexforum.com/uploads/default/original/3X/e/9/e9c90e775691e225d65bd92d9f223eab9a83d7da.gif) was the best gif I could find of what I’m talking about. You have to trust me that ours is smoother than that.

There are also curved sleds attached to the bottom of the conveyor on our robot. They were also lost but here’s the adobe illustrator cutout. These ramps provided a smooth transition between the ground and the conveyor surface.

![Adobe Illustrator cutout of the curved conveyor sleds](img/conveyor-sled-cutout.png)

At the very top of the conveyor are two flexible wheels that allow the ring to flip more easily. Again, I have no good video of this, but because the wheels are smaller than the effective radius of the conveyor at the top, they slow the bottom of the ring down while the middle and top are still being pushed. Since they have good grip on the ring, the only way for the ring to not slip against the flex wheels while being pushed by our conveyor is to flip the bottom upside down, allowing us to score.

### Lady Brown

![Lady Brown mechanism CAD](img/lady-brown-cad.png)

![Lady Brown arms and flex wheels, detail](img/lady-brown-arms-detail.png)

With no context, this mechanism name makes no sense. It’s named after the background music of the youtube video where the inventors revealed it.

(Apparently, it was inspired by one of the teammates’ mothers when she got angry)

The video is linked above, but [here's](https://photos.app.goo.gl/HPBsGBnSqkAsmpg6A) the link again.

The whole point of this is to catch the ring when it’s at the top of our scoring belt, reverse the conveyor to unlatch the hook from the ring, and then flip the ring forward onto the wall stake. The geometry and lengths you’re playing with here are difficult due to just how TALL these stakes are. Some teams, before worlds, implemented smaller lady browns that had a little arm that would push the ring out further when the lady brown was raised. The basic structure of robots in our weight and speed class looked something like this:  
![Sketch of the typical robot structure in this weight and speed class](img/robot-structure-sketch.png)

And the lady brown’s geometry was all about finding the right mounting point and length so that you’d:

-stop the ring inside the arms

-NOT stop the ring before the arms (i.e with the ‘thumb)

-Keep enough thumb friction to not drop the ring when the arm is raised

-be just the right length to reach the stake with the ring

-have good positioning when the arm is raised to be able to flip when aligned against the wall (i.e drive up, flip, score, move on)  
-Not get stuck on the ring when you released it after scoring

-**not be out of size**

Our design was an approximation of what felt right, but designing lady brown geometry was a choice between going by vibes or doing immense physics calculations, and we went with the former.

Anyways, that’s all I have on this robot. There’s more I could talk about, like the clamp design, motor distributions, or the hang/elevation mechanism, but there isn’t enough media to be able to properly demonstrate any of them. The hang is on the robot in the video, attached to the lady brown’s mounting arms, if you were curious.  
Also, yes, this was a solo CAD by me. My teammate didn’t CAD this, I did.
