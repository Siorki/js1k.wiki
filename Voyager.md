_"A space probe warp jumps from star system to star system, in a quest for a planet that could harbor life."_

This sentence, intended to have readers exercise their imagination onto a long trip in deep space, was the description to [Voyager](http://js1k.com/2015-hypetrain/demo/2361), my entry for [js1k 2015](http://js1k.com/2015-hypetrain/). It was strongly inspired from the oldschool blockbuster [Elite](http://en.wikipedia.org/wiki/Elite_%28video_game%29), and attempts to revive the tingling feeling of a pioneer discovering and exploring new planets. 

![Voyager](https://raw.github.com/Siorki/js1k/master/2015-hypetrain/wiki_images/mainimage.png)

Each sequence in the demo lasts 43 seconds and begins upon arriving into the immediate vicinity of a star, with the view slowly shifting to the planet nearby. The ship moves silently towards the planet, observes its rotation before engaging into hyperspace towards a new destination. A new sequence begins with a different star and planet. While there is an unbounded number of them, providing you wait long enough, they always
show up in the same order once you run the demo. This is the chart of the first 18 star systems :

![Space chart](https://raw.github.com/Siorki/js1k/master/2015-hypetrain/wiki_images/voyager_chart18.png) 

### Genesis of a galaxy

Looking at objects in space located vast distances from us, you actually observe them as they were back in time. And as recently as the beginning of 2015, there hadn't always been stars to watch. I had a few ideas and prototypes to work on, but nothing set in stone. On the one hand, there was an unfinished 2k demo initiated for [js1k 2014](http://js1k.com/2014-dragons/) (there was a tentative 2k category back then), showing a first-person view of a spaceship orbiting a planet, then slowly descending into the layers of the atmosphere, and dodging mountains until it would find a safe place to land. On the other hand, I had started experimenting with shade bobs, and attempted to synchronize them with a background music. The demo was derived from the first idea, borrowing rendering techniques from the second one.

### Sinusoidal tweening

The core of the animation routine revolves around this interpolation, also known as "in-out easing". A variable gets animated between an initial value A0 to a final value A1, in a given time interval. A straightforward way to implement it is to have a linear interpolation between the the values. The image below shows the associated curve, along with the application to a camera pan on a starfield background.

![Linear tweening](https://raw.github.com/Siorki/js1k/master/2015-hypetrain/wiki_images/linear.gif) 

It works as expected, however it lacks polish. The motions starts abruptly and ends the same way. It feels like jumping on a treadmill, staying aboard for a few meters then getting thrown off balance. In the real world, you do not get up to speed instantly : you start still, then accelerate. A more natural motion requires rounding the corners. In the demo I used `A0+(A1-A0)*(0.5-0.5*Math.cos(Math.PI*(T1-T0)))`,
which can be extended before and after to a [C1 function](http://mathworld.wolfram.com/C-kFunction.html). Mathematically speaking, it means that its first derivative is continuous, and since the first derivative of motion is speed, this ensures a smooth motion. Here it is applied to the same example :

![Sine tweening](https://raw.github.com/Siorki/js1k/master/2015-hypetrain/wiki_images/sine.gif) 

All animations inside the demo that have fixed starting and ending values(camera rotation, translation, planet size) share the same function, and last for the same duration - 300 frames, which is 10 seconds at 30 fps.

### Star system creation

It usually begins with a rotating accretion disk, with gravity condensing matter into a star until it reaches the critical mass to ignite. But this is a bit too much to fit into 1024 bytes, so there will be no proto-systems featured. We thus skip this phase and start with an already shining star and a single planet orbiting around it, just like in good ol'Elite.

A new star system is created when the time counter hits 0 (or 1275, where it gets reset to 0). A single parameter s accounts for all variability regarding the graphical aspect :
 - star color (see below)
 - star size (set to `s|40` to guarantee a minimum)
 - planet ground color
 - planet landmass
 
The planet surface is represented through a heightmap. I initially intended to have a map projection that would avoid distortion at the poles (or anywhere else) but this ended up being too costly in bytes. My best bet was finally to reuse the algorithm I devised two years ago for [Comanche](http://js1k.com/2013-spring/demo/1450) to generate a 256x256 map, with a few alterations. Instead of a river or canyon, the map is initalized with preset continents and oceans, so that the land will not be scattered into too many islands. The pseudorandom value controls the water level :

![Landmass](https://raw.github.com/Siorki/js1k/master/2015-hypetrain/wiki_images/landmass.png) 

The second stage uses marching ants to raise the ground around, like you would do while playing Populous. Instead of the complex formula used in Comanche, pseudorandom is controlled through a [logistic map](http://en.wikipedia.org/wiki/Logistic_map) in its chaotic range (r = 256/65 ~ 3.94), scaled to the interval `[0, 256[`. Value from the last iteration is kept for star size, planet colors, and as a seed for the next world.

### A dark star

The star is drawn to the cache once at the beginning of the sequence. This is done for speed issues, as `drawImage()` is faster than filling using a gradient, but not only : to save bytes, the same source is shared with the lens flare. However, the latter is way darker than the star. The trick used to draw the star is to set `globalCompositeOperation="lighter"` and copy the image multiple times at the same location. Red will add up and max out before green and blue, producing a burned white center with a colored outer shell :

![Global Composite Operation](https://raw.github.com/Siorki/js1k/master/2015-hypetrain/wiki_images/star_brightness.png) 

The color depends on the pseudorandom parameter : `rgb(50, 31+s%15&255, 15+s%32)`, yielding up to 256 different star colors :

![Star palette](https://raw.github.com/Siorki/js1k/master/2015-hypetrain/wiki_images/star_color.png)


### Caching and rendering

Each frame, the planet is rendered in the cache using raycasting, at a constant size of 150x150 pixels, no matter its actual size on screen. This technique keeps the rendering complexity constant, hence maintaining a stable frame rate. 

Items are drawn using the painter's algorithm, farthest to closest. The starfield is drawn first using multiple calls to `fillRect()` and features the warp effect : stars becomes lines then rectangles, using simple tweaks on height and width. A fractional width is used to control brightness, from gray (or even black, some stars are actually not visible since the rectangle is 0 pixels high) to bright white.

The planet is then copied from the cache, and scaled accordingly. At the end of the sequence, zoom factor gets above 1 and yields a pixelated result, but a choice was made to favor speed over quality. Multiple color schemes, depending on the pseudorandom value, are possible for the planet :

![Planet palette](https://raw.github.com/Siorki/js1k/master/2015-hypetrain/wiki_images/planet_color.png)

The star and lens flare are drawn last, using the ligher composite operation as described above. 2D transform operations are used to complete the animation, simulating the camera motion.


### Going further


Getting all the code into a single kilobyte was definitely a feat in compression. I had defined an initial, minimal feature set that got reduced below the threshold right before the initial deadline (February 28th), leaving room for more shine and details .. and extra time to create those. The minification activity served as a field test for experimentations on [RegPack](https://github.com/Siorki/RegPack), that will make it to the [next major version](https://github.com/Siorki/RegPack/milestones/4.0) of the tool.

As usual with js1k, some features did not make it into 1024 bytes : background galaxy, atmospheric glow and haze, improved warp, multiple planets around the same star. Maybe not yet, as the idea of a follow-up is slowly coalescing : did I mention the demo was inspired by Elite ? This would definitely be a challenge to recreate for [#js13kgames](http://www.js13kgames.com), but after all there are still 12 kilobytes left...
