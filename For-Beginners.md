---

#Basic Neural-Style Commands:

---

* The `-init` parameter is by default set the `random`, though from what I have seen, most people get better results by setting it to `image`.

* I would also suggest using a `-seed` value of your choice, or a random value. The `-seed` value will let you run the exact same command again, to create the exact same image. This is useful for experimenting with parameters, while ruling out changes due to the default random `-seed` value that Neural-Style uses.


---

Content And Style Image: 

---

* Neural-Style uses a neural network to perform artistic style transfer, and as such it's easier to think of it as an AI (though neural networks are not AI and are seen as a stepping stone towards to creation of real AI). This means that in addition to your chosen parameters, the [model](https://github.com/jcjohnson/neural-style/wiki/Using-Other-Neural-Models) (AI brain) you are using will affect the abilities of Neural-Style. This also means that the lighting, details, and other aspects of an image, will affect Neural-Style as well.

* Neural-Style does not understand what "image quality" is. This means that [using a low quality or low resolution style image will result in a blurry output image](https://github.com/jcjohnson/neural-style/wiki/Content-Image-and-Style-Image-Preparation).

---

Scripts:

---

* [Neural-Style scripts](https://github.com/jcjohnson/neural-style/wiki/Scripts) are essentially add-ons for Neural-Style. Though in some cases, they are actual modifications of the Neural-Style, instead of new ways to use the normal code.  

---