[**"Choose your princess"**](http://js1k.com/2014-dragons/demo/1847) is my entry to the [2014 edition of js1k](http://js1k.com/2014-dragons/). 
It consists in a simple ping-pong morphing animation between two images.

The novelty is not in the concept, but rather how such an effect can be squeezed into 1024 bytes only. 
Achieving this involves a specific representation of the images, weighing less than 500b each, yet versatile enough to allow for some lightweight processing.

This article illustrates the steps that punctated the development of this idea into a (small and dense) demo. It pays little tribute, though, to the 20+ days of CPU crunching that were required to achieve such a result.


## How did we get there ?

I considered and experimented several ideas before settling for this one. Some got discarded in the process, either that they were not flashy enough or there was no way they would look good in 1k. Others are still there and may get polished and submitted to future editions of the jam.
The initial spark came from reading [an article by Iñigo Quilez](http://www.iquilezles.org/www/articles/genetic/genetic.htm), describing how he used genetic algorithms to turn an image into a set of 1.000 points of various sizes and colors. Stacking those points together produced a very neat approximation of the original picture, that fits into merely 6 kilobytes (6 bytes for each point : XY coordinates, radius, RGB color). While 6.000 bytes was still too much as far as js1k is concerned, I reckoned that something could be derived from the idea and tailored to the 1k environment.

The article explained the principle in clear terms and illustrated it with a couple of examples, yet did not give any specifics regarding the implementation. So it was time to step into the experimentation phase and conduct tests of my own. 

From the beginning it was clear to me that a static picture, not matter how detailed, would simply not cut it. A major and hidden rule of js1k : **if at first it seems doable, it will be too simple!** A good entry that could compete for the top 10 needed more shine than that ... an animation of some kind, a magnifying effect, a rotozoom maybe. Or a second image, and some transition in between. A morphing ! Once the idea came, it stood out as a blueprint. Of course, that meant the kilobyte had to be shared between the two pictures. Counting roughly 400b for the rendering code left no more than 300b for each image. I knew that was near the boundaries of the impossible, yet not sure on which side.


## From circles to lines

Getting the genetic algorithm right was not the difficult part. Getting the images right definitely was. Early attempts with pictures of wildlife gave poor results. Many circles were wasted on small hue variations from the background, whereas eye-catching details were superbly ignored and blurred into the same color. I read the article again and realized that both illustrations were portraits. Maybe this was the way to go. Remembering portrait photography and impressive results obtained with monochromatic pictures, I switched from RGB to grayscale : having only one value for the luminance instead of three for RGB would help drive the size of the compressed image further down.

The second batch of tests hinted that the concept could be viable. From this turning point on, the question was no longer "can it be done ?" but rather "how to compress this as much as possible into 1k ?". So far, I had been using flat-color circles, so the rendering code was small and straightforward, but the resulting images were a bit crude and lacking polish. I tried smooth circles like the reference article was showing, however achieving this in Javascript through `createRadialGradient()` proved slow and inefficient. This was not much an issue for the demo itself, as the renderer could still exceed 50 FPS, but it hindered the research process. With flat circles, the genetic algorithm could top one million generations in a night. Smooth circles made it several times slower, up to the point that it would not get a reasonable convergence over the night. Game over for smoothing.

I noticed, both in my experiments and the illustrations of the article by I.Quilez, that several points with a similar color were frequently lined up. I could use a single line, or maybe a couple of them, to replace all those points, with a net gain in size. Compared to a point, a line would only need an extra set of coordinates - two bytes. One point was 4 bytes (X, Y, Radius, Luminance). A line would only be 6, so it could replace two points and still save as many bytes. Additionally, Javascript provides an easy way to draw thick lines with rounded caps by setting the `lineWidth` and `lineCap` attributes of the context. And if a circle was really what was needed, a line of zero length would mimic it perfectly. _(This turned out to be wrong or at least not cross-browser : Firefox behaves as I describe, while Chrome draws nothing if the start and end coordinate of the line are the same. I ended up tweaking a couple of lines in the post-processing stage to circumvent this issue.)_

300 bytes were enough space for either 75 circles or 50 lines. I ran simulations side-by-side, with each compressed image scoring according to a distance function with the original (sum for all pixels of the squared difference). The lower the score, the lesser the error, the closer the compressed image would be from the original. Scores from the line-compressed images where only marginally better from the circle-compressed ones, but to the human eye they looked more natural. Out with circles, in with lines.

![Circles #1](https://raw.github.com/Siorki/js1k/master/2014-dragons/wiki_images/img1_circles.png) 
Early runs on #1, circles vs lines.
![Lines #1](https://raw.github.com/Siorki/js1k/master/2014-dragons/wiki_images/img1_lines.png)



## Code minification : the renderer

Let's have a break while the CPU is doing its best to pack the images, and address the rendering code in the meantime. The initial version quickly put together as a proof-of-concept used had a single array containing the two images concatenated, and bounced from one image to the other one by blending the coordinates. It was not very smart, but it did its job :

```javascript
function drawView() {
	c.fillStyle="#000";
	c.fillRect(0,0,240,240);
	c.lineCap="round";
	var coef =.5+.5*Math.cos(time*3.1416/64);
	var i=0;
	var nb=6*50-1;
	while(i<nb) {
		c.strokeStyle = "hsl(0,0%,"+(coef*lines[i++]+(1-coef)*lines[i+nb])+"%)";
		c.lineWidth=0|(coef*lines[i++]+(1-coef)*lines[i+nb]);
		c.beginPath();
		c.moveTo(coef*lines[i++]+(1-coef)*lines[i+nb],
			 coef*lines[i++]+(1-coef)*lines[i+nb]);
		c.lineTo(coef*lines[i++]+(1-coef)*lines[i+nb],
			coef*lines[i++]+(1-coef)*lines[i+nb]);
		c.stroke();
	}
}
```

You already noticed it was written with entropy packing (JsCrush, RegPack ...) in mind. The goal was of course to get the routine as small as possible. The 400 bytes mentioned above were not a target but a starting point ! Every byte saved on the code would then be used to add more details on the images. Of course, using arrays to store images was an intermediate step during the development phase, and in the end they would be replaced by strings, with the ASCII code used as the value. UTF-8 encoding meant that every character above 127 would be encoded in two bytes or more, so to maintain the best compression rate I had to keep coordinates below the threshold. Luminance was in the range [0-100] so not much of an issue, but the coordinates could climb well above. I had chosen 240 as the image size instead of 256 after noticing that several lines ended beyond the borders. This also had the fortunate side effect to let me offset the rendering to save some space(read below). Halving all coordinates before encoding to the string, and multiplying them by two in the renderer did it, although it meant sacrificing some precision.

The other steps of minification are quite obvious : expand variables, embed instructions in calls, have repeating patterns to get the best results with the packer. Bytes were eaten one at a time, with difficulty increasing at each step. An important gain was obtained by interleaving images in the string (every odd byte belonging to one image, every even byte to the other one) and iterating them end to beginning. The initial code also had a black square painted as the background `c.fillStyle="#000";c.fillRect(0,0,240,240);` worth 43 bytes, which was replaced by a black line, width 120, drawn from (120,2) to (120,240), prepended to each image. This cost only 12 bytes and had a nicer, rounder look. The final unpacked code looks like that :

```javascript
t=w=0;
c.lineCap="round";
setInterval( function () {
	for(i=732;i;)
		c.strokeStyle = "hsl(16,30%,"+((Math.cos(t/20.372)+1)*x.charCodeAt(--i)+(-Math.cos(t/20.372)+1)*x.charCodeAt(--i))/2+"%)",
		c.lineWidth=(Math.cos(t/20.372)+1)*x.charCodeAt(--i)+(-Math.cos(t/20.372)+1)*x.charCodeAt(--i),
		c.beginPath(),
		c.moveTo((Math.cos(t/20.372)+1)*x.charCodeAt(--i)+(-Math.cos(t/20.372)+1)*x.charCodeAt(--i),
				 (Math.cos(t/20.372)+1)*x.charCodeAt(--i)+(-Math.cos(t/20.372)+1)*x.charCodeAt(--i)),
		c.lineTo((Math.cos(t/20.372)+1)*x.charCodeAt(--i)+(-Math.cos(t/20.372)+1)*x.charCodeAt(--i),
				 (Math.cos(t/20.372)+1)*x.charCodeAt(--i)+(-Math.cos(t/20.372)+1)*x.charCodeAt(--i)),
		c.stroke();
	w=w?--w:++t&63?w:99	
}, 40)
```

I spent two bytes giving the images a warmer sepia look using hsl(16,30%,luminance) rather than the cold grayscale. A word on the next-to-last line `w=w?--w:++t&63?w:99` which seems cryptic at first : it is in charge of pausing the animation on each portrait. t represents the animation step and increases only if w is zero. w is the pause delay set to 99 at either end of the animation. This is characterized by t being a multiple of 64 (and t/20.372 a multiple of pi). Once packed, this code is 283 bytes long. Adding 5 bytes to assign the string value, and 12 bytes for the black background gives a net total of 300 bytes, giving each image slightly more than 360b, or a grand total of 60 lines. From this point on, I ran the algorithm with those 10 extra lines.

_Last minute : p01 demonstrated his unmatched hand minification technique and managed to shorten the code by 25 bytes, without help from any crusher. This extra space could have hosted 2 more lines for each image._


## Choice of source image

Back to the visual aspect of the demo. At that point the goal was to make the most of 60 lines and getting, if not the closest match to the original picture, at least a result that was visually appealing. Not any image could be easily approximated in 360 bytes, and early experiments gave me hints on some characteristics that would be needed to achieve a nice result. I then proceeded to select the first batch of pictures according to those criteria.

I could have convinced a few friends to model for me and tried to beat the odds against my lack of photographic skills, but I instead decided to turn towards the biggest image source at hand - namely the Internet. Of course there were some caveats to that decision, such as most of the pictures being copyrighted. Fortunately, this is only "most", not "all", and I would like to thank the authors that chose to publish their work under [Creative Commons licenses](http://creativecommons.org/licenses/). Flickr search, even more than Google search, helped me gather those input images I needed. The search showed many results, yet only a few were in line with the list of requirements I had defined :
 
  - women pictures only (usually smoother traits, and for next criterion)
  - long, dark hair (easily represented by a black background)
  - cropped face must be at least 240x240, preferably twice that size
  - no eyeglasses nor ornament of any kind (wasted lines)
  - small or discrete earrings, if any
  - no strange shadows nor lights
  - preferably good contrast, although this can be edited

I started with a first set of eight images, three of which I quickly discarded. The illustration below presents those images, along with the best match obtained with the algorithm. Credits are given at the bottom of the page.

![Original #1](https://raw.github.com/Siorki/js1k/master/2014-dragons/wiki_images/original1.png) #1
![Compressed #1](https://raw.github.com/Siorki/js1k/master/2014-dragons/wiki_images/compressed1.png)

![Original #2](https://raw.github.com/Siorki/js1k/master/2014-dragons/wiki_images/original2.png) #2
![Compressed #2](https://raw.github.com/Siorki/js1k/master/2014-dragons/wiki_images/compressed2.png)

![Original #3](https://raw.github.com/Siorki/js1k/master/2014-dragons/wiki_images/original3.png) #3
![Compressed #3](https://raw.github.com/Siorki/js1k/master/2014-dragons/wiki_images/compressed3.png)

![Original #4](https://raw.github.com/Siorki/js1k/master/2014-dragons/wiki_images/original4.png) #4
![Compressed #4](https://raw.github.com/Siorki/js1k/master/2014-dragons/wiki_images/compressed4.png)

![Original #5](https://raw.github.com/Siorki/js1k/master/2014-dragons/wiki_images/original5.png) #5
![Compressed #5](https://raw.github.com/Siorki/js1k/master/2014-dragons/wiki_images/compressed5.png)

![Original #6](https://raw.github.com/Siorki/js1k/master/2014-dragons/wiki_images/original6.png) #6
![Compressed #6](https://raw.github.com/Siorki/js1k/master/2014-dragons/wiki_images/compressed6.png)

![Original #7](https://raw.github.com/Siorki/js1k/master/2014-dragons/wiki_images/original7.png) #7
![Compressed #7](https://raw.github.com/Siorki/js1k/master/2014-dragons/wiki_images/compressed7.png)

![Original #8](https://raw.github.com/Siorki/js1k/master/2014-dragons/wiki_images/original8.png) #8
![Compressed #8](https://raw.github.com/Siorki/js1k/master/2014-dragons/wiki_images/compressed8.png)


## Use of manual edition

The search tool _(lineCompressionGray.html)_ combined gradient descent, genetic algorithm with crossbreed and random mutations. It fared quite well, although it tended to get locked in a local minimum somewhere between 100k and 1M generations. I got into the habit of stopping the simulations at the latter boundary, saving the result, and restarting from scratch. Mileage and score would vary from one run to another due to the randomness of the algorithm. One major factor seemed to be how the overall face shape was represented by the lines. Some rendered pictures had great eyes but a blurry nose. Others would get a good match on skin tones and shadows but fail the details on the features. To the human eye, being able to recognize those features is paramount. To the algorithm, all pixels are equal, whether they are located around the eye or in the middle of the forehead.

I tried to feed the algorithm with the results of two past runs, in an attempt to have it merge the best of both, but without much success. If the scores where too different, the worst one would get quickly ousted. If not, replacement would only happen if the lines shared the same index. I once considered turning the code into a [Cellular Evolutionary Algorithm](http://http://en.wikipedia.org/wiki/Cellular_evolutionary_algorithm), and instead went on to develop another tool, to be able to manually edit all components of the lines. A few days later, it also featured line reordering, manual drawing, and matching between two images. 

That tool _(manualLineEditor.html)_ made it easier to combine subsets from two different runs. It also let me manually relocate lines or redraw whole features, I even went on to hand draw the whole image, one line at a time. The latter result was far from perfect, borders were off by a few pixels, and as to prove it the computed score sucked. However, a gradient descent later, it was more than presentable. Even better, using it as an input for the genetic algorithm yielded more improvements, cutting the score by about 20% compared to the original runs. Picking the best from two or three resulting images produced a result a was happy enough with - time to move on to the next stage.


## Issues with image #1

I had chosen images #1 and #8 for the demo over the others. Both had two or three lines that did not matter much and that could be moved around, which would become important to balance the matching. But there was another step to perform in between and I did not expect what was coming. Each picture had become a set of lines that was represented as an array containing 360 positive integers. Minifying it was performed by encoding it into a string, which required halving all coordinates as they had to fit into the ASCII set. The rendering code would then multiply everything by two to restore the picture, making it at worse off by a single pixel.

This worked well on image #8. You could hardly tell the image with rounded coordinates from the other one, even less if you never saw the original picture. Image #1 was a completely different story. A single pixel off every coordinate was enough to unbalance the image, create overlaps where there should not be, or have a line cross another line instead of bordering it. The renderered picture just did not feel right, as if the princess had turned into a witch. I had to admit that maybe the apple was poisoned, and turn back to Flickr to find another innocent victim. I was fortunate to get another one, whose image was captured into 60 lines in three days only.


## Pixels in flight

At the end of this stage, I had two images stored as sets, each one made of 60 lines. Turning this into an animation seemed straightforwards, as it simply required to blend the coordinates using the code described above on that page. Well, it worked, at least on a technical standpoint. The resulting effect was not that of a morphing : the picture disappeared in a swarm of pixels, which were sent flying everywhere, then rearranged themselves at the last second into the second picture. The reverse animation felt exactly the same.

The effect was not exactly what I had in mind. For a morphing, a feature from the first picture had to transform into the same feature in the second one, even though they may have different locations or colors. So a line representing a eyebrow in the first picture should be matched with an eyebrow in the second picture, not a lip, a nostril or anything else. The matching was done by index : the first line from the first picture would be matched with the first line from the second one, and so on. Changing the match was done by reordering lines inside a image, which became tricky if they overlapped, as the display order was also changed. The manual edition tool was a great help here, however I also recorded everything to a spreadsheet to track what every line represented in both images. Color-coding the subsets (mouth, left eye, nose ...) helped getting them to match together, first at subset level, then for each line individually.

It proved very difficult to get a close-to-perfect match. Some features were represented by more lines in one picture than in the other. Lines belonging to the same feature where stacked in the opposite order. The overall shape was different and had lines on one side rather than the other one. On the whole, the images had some dissimilarities that were hard to work with. Having a few spare lines that could be easily moved around helped to achieve the matches and compensate for a difference in numbers. 


## Image compression and offset

Storing the images into a string had some catches, which I was familiar with since the development of RegPack. I already mentioned characters beyond the 7-bit ASCII limit being expanded to several bytes. But even below the threshold, everything is not straightforward. For instance, characters 0, 10, 13 and 127 cannot be represented directly inside a Javascript string. You instead need an escaped sequence such as \x0a, which takes 4 bytes and pretty much defeats the purpose of compression. Of course, I had images that contained those values (except for 127, a consequence of scaling down to 240 pixels). Upon meeting those, the encoder simply increased them by one. For colors, this would not be visible. For coordinates or line width, I had to hope for the better.

Forbidden values were not the only hazards. Backslashes proved tricky, as they had to be escaped (+1 byte). Same went for either the single quote, or the double quote, depending on which one was used as delimiter for the string. The encoder counted how much occurrences there was of each one in the string, and wrapped it with the one having the least occurrences.

Having coordinates supposedly in the [0-120] range had another positive consequence. It gave the opportunity to offset the image by a few pixels, as long as every coordinate remained below 127. Moving both images by a pixel to the right would not change much the experience for anyone watching the demo, yet would turn a 10 (forbidden) into a 11, or a 34 (double quote, has to be escaped) into a 35. Of course, it would also turn a 33 into a 34, so the double-edged sword must be used with caution. I completed the encoding tool (_lineEncoder.html_) by giving it a search function over the (x,y) admissible offset space, which counted the forbidden values and those needing an additional escape character. The final images were offset by (5,1), which saved 5 bytes (5 escaped characters) compared to the initial (0,0). This was enough to bring the entire entry to exactly 1024 bytes. And it bordered the animation with a narrow white margin on the left, which to me improved the appearance of the demo.


## Conclusion

Unlike 2013, I did not spend a whole month minifying the code until it fitted in the 1024-byte limit. The image data served as the adjustment variable, so packing the code more tightly was useful to bring in more details, but not a requirement to get under the limit.
The compression algorithm worked well, yet I reckon it can be improved to obtain directly demo-grade results without relying on human input. Matching the features from the two images took a long time, and even now I have no idea on how to perform it but manually.

Early in the process I considered adding a 2k demo with a morphing between 4 or even 5 pictures. Realizing after the battle the amount of work involved with only two of them, I am quite glad having given up quickly on that idea. I would like to thank all of you that went through this really long text, hope you learnt something from it. Many thanks also to everyone that watched the demo, and in particular to all of you who took the time to give me feedback, hints and suggestions. And to answer the rhetorical question I asked at the beginning, I was definitely not certain early on that this could be done in 1k. But each year we are pushing the limits of the impossible, and having fun doing it. This is certainly the most important aspect of js1k !


## Credits

 #1 "Look into my eyes..." by Rakesh JV, [cc by-nc 2.0](http://creativecommons.org/licenses/by-nc/2.0/)
http://www.flickr.com/photos/the_lightwave/7001125570/

 #2 "Edited..." by Arentas, [cc by-sa 2.0](http://creativecommons.org/licenses/by-sa/2.0/)
http://www.flickr.com/photos/boolve/3893699056/

 #3 "Black and White Classic Portrait" by Vincent_AF, [cc by-sa 2.0](http://creativecommons.org/licenses/by-sa/2.0/)
http://www.flickr.com/photos/archetypefotografie/5619426055/

 #4 "BEATRICE" by Fabio Gismondi, [cc by-nc-sa 2.0](http://creativecommons.org/licenses/by-nc-sa/2.0/)
http://www.flickr.com/photos/fabiogis50/3198272909

 #5 "Marion" by Alain Bachellier, [cc by-nc-sa 2.0](http://creativecommons.org/licenses/by-nc-sa/2.0/)
http://www.flickr.com/photos/alainbachellier/3292782779/

 #6 "Portrait" by Luigi Morante, [cc by 2.0](http://creativecommons.org/licenses/by/2.0/)
http://www.flickr.com/photos/eudaimos/3350612021/

 #7 "Dani Goes Brunette" by Kevin McShane, [cc by-nc 2.0](http://creativecommons.org/licenses/by-nc/2.0/)
http://www.flickr.com/photos/lobraumeister/4003365351/

 #8 "Portrait" by Jose Carlos Fernandez, [cc by-nc 2.0](http://creativecommons.org/licenses/by-nc/2.0/)
http://www.flickr.com/photos/josecarlosff/6808640749/

