Color adjustment module with various functions including RGB conversion

```python
import image_processing as imp
from image_processing  import im_processing,color_adjust
```
----
##### CLASS `intensity_plot(self,img,resize=.5,cmap='plasma'):::`	
Generates a intensity plot 
- Input:
     - img:: image nd numpy array. Must be gray scaled. If not, autonomously done 
     - resize:: resizing factor. Float in range [0,1] or can be None for no image resize. Matplotlib surface function is very computationally expensive and resizing is strongly suggested. 
     - cmap:: matplotlib cmap ['viridis', 'plasma', 'inferno', 'magma', 'cividis'] 

###### `.show(self,view=(85, 0),title='Pixel Intensity',figsize=(15,10),plot=True)`::
- Input:
     - view:: 1x2 array,list,tuple - (vertical axis angle of rotation, horizontal axis angle of rotation)
     - title:: img title 
     - figsize = figure size 
     - plot:: plot figure  
- Output:
     - Intensity plot 

```python 
>> img = im_processing.cv_read('images/img_1.jpg','RBG') #load RGB 
>> color_adjust.intensity_plot(img,resize=.5).show(view=(70, 10)) #will automatically gray scale and then plot pixels
"Image must be 2D grey scale... Gray Scaling..." 
Resizing (491, 640)....... New Shape (245, 320)
```
Below are image intensity plot examples

<p float="left">
  <img src= "https://github.com/eddymina/image-processing-toolkit/blob/master/images/intensity1.png" width="500" />
  <img src= "https://github.com/eddymina/image-processing-toolkit/blob/master/images/intensity_plot.png" width="300" />

.... and some fast fourier transform (see [module](https://github.com/eddymina/image-processing-toolkit/wiki/fourier_analysis)) intensity plot examples


  <img src= "https://github.com/eddymina/image-processing-toolkit/blob/master/images/intensity2.png" width="450" />
  <img src= "https://github.com/eddymina/image-processing-toolkit/blob/master/images/intensity3.png" width="450" />
</p>

def rgb2gray(rgb):

def rgb2bgr(RGB):

def bgr2rgb(BGR):

def rgb2yiq(RGB,norm=True)

color_isolation(img)

mean_subtraction(img,sig=1)

```python

import image_processing as imp
from image_processing  import im_processing,color_adjust,im_processing
import matplotlib.pyplot as plt
import numpy as np

img = imp.cv_read('images/einstein.jpg','RGB') #load RGB

gray= color_adjust.rgb2gray(img)

R,G,B= color_adjust.color_isolation(img)

dim = np.zeros(img.shape[0:2]).astype(int)
R,G,B=np.stack((R,dim,dim), axis=2),np.stack((dim,G,dim), axis=2),np.stack((dim,dim,B), axis=2)

mean = color_adjust.mean_subtraction(img)

gray_adj = color_adjust.grey_level_adjust(gray,grey_levels=100)


ims= [img,gray_adj,gray,mean,R,G,B]

titles= ["Original Image",'Grey Bit Adjustment',"Gray Scaled",'Mean Subtraction',
"Red", "Green","Blue"]

color_adjust.intensity_plot(im_processing.resize(gray,300,300)) #v


imp.im_subplot(ims,shape=[3,3],titles=titles,suptitle="Some Tools in Color_Adjust Lib") #plot img subplot for comparison 
```

<p align="center"> 
<img src="https://github.com/eddymina/image-processing-toolkit/blob/master/images/einstein_plots.png">
</p>