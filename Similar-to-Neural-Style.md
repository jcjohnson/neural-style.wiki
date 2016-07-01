---

[CNNMRF](https://github.com/chuanli11/CNNMRF)

- code for paper "Combining Markov Random Fields and Convolutional Neural Networks for Image Synthesis".

- Seems to work well for using real images as styles.

- Work similar to Neural-Style in how you input your commands. Requires a style image and content image, just like Neural-Style. 


---

[Neural-Doodle](https://github.com/alexjc/neural-doodle)

- Turn your two-bit doodles into fine artworks with deep neural networks, generate seamless textures from photos, transfer style from one image to another, perform example-based upscaling, but wait... there's more! (An implementation of Semantic Style Transfer.)


---

[Deepdream](https://github.com/google/deepdream)

- Used to create those trippy dream like images 


---

[Image Analogies](https://github.com/awentzonline/image-analogies)

- This is basically an implementation of this ["Image Analogies" paper](http://www.mrl.nyu.edu/projects/image-analogies/index.html), In our case, we use feature maps from VGG16. The patch matching and blending is inspired by the method described in ["Combining Markov Random Fields and Convolutional Neural Networks for Image Synthesis"](https://arxiv.org/abs/1601.04589). Effects similar to that paper can be achieved by turning off the analogy loss (or leave it on!) --analogy-w=0 and turning on the B/B' content weighting via the --b-content-w parameter. Also, instead of using brute-force patch matching we use the [PatchMatch](http://gfx.cs.princeton.edu/gfx/pubs/Barnes_2009_PAR/index.php) algorithm to approximate the best patch matches. Brute-force matching can be re-enabled by setting --model=brute



---

[fzliu's Style-Transfer](https://github.com/fzliu/style-transfer)

- Neural net operations are handled by Caffe, while loss minimization and other miscellaneous matrix operations are performed using numpy and scipy. L-BFGS is used for minimization.

- Can use GoogLeNet models? 

---

