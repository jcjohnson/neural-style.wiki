---

By modifying the style image or content image, you can change the output image produced by Neural-Style. 

**Content Image:** 

- Waifu2x can be used to increase the quality of your style image, resulting in a better output image.

- Manipulating the image colors.

- Darkening or brightening the image.

- Decreasing the image resolution can change the output. 

**Style Image:**

- Waifu2x can be used to increase the quality of your style image, resulting in a better output image. 

- Manipulating the image colors.

- Darkening or brightening the image.

- The quality/resolution should be kept as high as possible so that the output image is not blurry. 

---

**Content Image And Style Image Resolution:**

---

![](https://i.imgur.com/aZi9a67.jpg)

As you can see in the above comparison, changing the resolution of the content image creates interesting results. The neural net is able to predict what the image would look like if it were a higher resolution. As the resolution of the content image is lowered, it becomes more difficult for the neural net to predict what the content image would look like if it were a higher quality. Keep in mind that the model used in the above example image, was trained on 224x224 images. The comparison image is of the output's at iteration 50. The comparisons at iteration 250 and iteration 500, can be viewed here: https://imgur.com/a/vA95Y  

---

![](https://i.imgur.com/12zmkHN.jpg)

As you can see in the above comparison, changing the resolution of the style image degrades the output quality. 


---

**Output Image Processing:**

---

Making your output image look better with [GIMP](https://www.gimp.org/):

* [White Balance](https://docs.gimp.org/en/gimp-layer-white-balance.html) 

* [Color Enhance](https://docs.gimp.org/en/plug-in-color-enhance.html).

---


![](https://i.imgur.com/PIQzzQ6.png)


Though when you add in other styles into your original output image, make sure you run the same Neural-Style settings, but with all the style images that were used in the original Neural-Style outputs, for U-Pres.


![](https://i.imgur.com/P8Gnwyi.png)

![](https://i.imgur.com/j7Tm0mi.png)

![](https://i.imgur.com/ddHaNpq.png)






---