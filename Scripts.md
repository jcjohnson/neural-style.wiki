---

[neural-channels.lua](https://gist.github.com/htoyryla/fe6dd64611638b3db89755d68735d3e3)

* This modified version of neural_style.lua adds the ability to manipulate the channels, used by each layer. It's basically selected channels emphasis, similar to how DeepDream images can be created with specific content using specific channels (Like in the Tensorflow DeepDream examples on the Tensorflow Github page.)

---

[neural_style_time.lua](https://gist.github.com/ProGamerGov/0209dc0b0ab80a286d961a7e3bfaa271)

* This modified version of neural_style.lua adds the ability to keep track of elapsed time with the use of the `-time` parameter. This new parameter is used in a similar way to the existing -normalize_gradients parameter, as it doesn't not take any values or strings, and instead the time keeping feature is enabled simply by using it.

---

[neural_mirage5.lua](https://gist.github.com/htoyryla/806ca4d978f0528114282cd00022ad71)

* This modified version of neural_style.lua is based on htoyryla's blog post [here](http://liipetti.net/erratic/2016/04/20/getting-the-space-back/).

* This modified version of neural_style.lua adds two new features. It allows the user to use a model's FC Layers for using in style transfer. The weight of the FC Layers can be independently controlled with the new `-fc_weight` command, while the normal content and style transfer layers are controlled with the normal `-content_weight`, and `-style_weight` commands.

* The other feature this modified neural_style.lua adds, is the ability to display what the network is seeing in terms of what classes it was trained on. Though this feature only works with models that have an associated class list text file. 

---

[Neural-Tools](https://github.com/ProGamerGov/Neural-Tools)

* This project currently implements Scale Control, and Color Control (Luminance-Only style transfer, and color matching with histogram matching) in Neural-Style using external Python scripts. The external scripts allow for the features to be used on pretty much any other style transfer system. 

* The features come from the [Controlling Perceptual Factors in Neural Style Transfer](https://arxiv.org/abs/1611.07865) research paper.

* The Neural-Tools wiki (includes extensive usage information and results for comparison with normal style transfer), can be found [here](https://github.com/ProGamerGov/Neural-Tools).


---

[nt_yuv_hist.lua](https://gist.github.com/htoyryla/af9de7a712d74d12f5d3acc7725e6229)

* See this [comment here](https://github.com/jcjohnson/neural-style/issues/376#issuecomment-280848046), for more information. 

* This modified version of neural_style.lua implements luminance style transfer. 

* The feature idea comes from the [Controlling Perceptual Factors in Neural Style Transfer](https://arxiv.org/abs/1611.07865) research paper.

---

[Neural-Display](https://github.com/ProGamerGov/Neural-Display)

* Display your styled outputs alongside their content and style image(s), in a single image.

---

[Neural-Graph](https://github.com/ProGamerGov/Neural-Graph)

* Features a modified neural_style.lua script that creates a more [CSV](https://en.wikipedia.org/wiki/Comma-separated_values) friendly terminal output. 

* Simple graphing script to graph the loss values. 

---

[Neural-Tile](https://github.com/ProGamerGov/Neural-Tile/)

* A fork of [Larger-Neural-Style](https://github.com/0000sir/larger-neural-style).

* Solves all of the issues that the Larger-Neural-Style script had. The math behind the tiling process has also been completely redone. 

* Supports multires and features different variations of the script for different tile combos. For example: 3x3, 2x2, 2x1, and 1x2 tiles.

---

[multiscale-nueral-style](https://github.com/bododge/multiscale-nueral-style)


* A companion shell script for automating and creating a series of neural style images starting with a smaller size and cycling the way up through larger sizes, and defining logic for upsizing operation with a few memory saving tricks along the way. This script was inspired by [jcjohnson's example multires script](https://github.com/jcjohnson/neural-style/blob/master/examples/multigpu_scripts/starry_stanford.sh).

---

[multires.sh](https://gist.github.com/jcjohnson/ca1f29057a187bc7721a3a8c418cc7db)

* A simple script made by jcjohnson which slowly increases output image_size while using each output as the init_image value of the next run through with Neural-Style. 

* More information the multires script can be found [here](https://github.com/jcjohnson/neural-style/issues/351).

---

[Neural-Zoom](https://github.com/ProGamerGov/Neural-Zoom) 

* For creating endless zooming gifs/videos with Neural-Style, like those seen in Deepdream projects.

---

[Larger-Neural-Style](https://github.com/0000sir/larger-neural-style)

* It creates larger Neural-Style images through automated tiling. 

* A shell script which automates the "tiled u-pres" process described [here](https://github.com/jcjohnson/neural-style/wiki/Techniques-For-Increasing-Image-Quality-Without-Buying-a-Better-GPU).

---

* [Neural-Delta](https://gist.github.com/htoyryla/cd0e75ab148a8e526b58e24826ce23a4) 

* Posted by htoyryla [here](https://github.com/jcjohnson/neural-style/issues/325)

* It is used instead of the default neural-style.lua

---

[convis](https://github.com/htoyryla/convis)

* A tool to visualize convolutional layer activations on an input image.

* Creates images in which the input image is highlighted by each filter in the given conv layer.

* It basically lets you see what Neural-Style sees on an image.

---

[Neural-Style-Gradient](https://github.com/bododge/neural-style-gradient)

* This bash scripts creates a gradient of style transfer images using jcjohnson's neural-style script. This is intended to help anyone who wants to use the NIN model and figure out the best parameters. The .sh file is well commented so you should have an easy time making edits to whatever you like. 

---