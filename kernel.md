### `kernel`
Module with a variety of simple kernels ranging from gaussian to image sharpening 

```python 
import image_processing as imp
from image_processing  import im_processing,kernel
```

----
##### CLASS `edge_filter::`	
Series of edge finding kernels

- Input:
     - img:: Numpy array (INTENDED FOR GRAY SCALED IMGS) 

###### `edge_filter(img).high_pass()::`	
- Output:
     - high pass filtered mig 
```
kernel:

[[-1 -1 -1]
 [-1  8 -1]
 [-1 -1 -1]]
```
###### `edge_filter(img).schnarr_filter()::`	
- Output:
     - schnarr filter img 
```
kernel:

[[ -3   0   3]
 [-10   0  10]
 [ -3   0   3]]
```
###### `edge_filter(img).sobel_x()::`	
- Output:
     - sobel xaxis filter  
```
kernel:

[[-1  0  1]
 [-2  0  2]
 [-1  0  1]]
```
###### `edge_filter(img).sobel_y()::`	
- Output:
     - sobel y axis filter 
```
kernel:

[[-1 -2 -1]
 [ 0  0  0]
 [ 1  2  1]]
```
###### `edge_filter(img).laplacian()::`	
- Output:
     - Laplacian filter result 
```
kernel:

[[ 0  1  0]
 [ 1 -4  1]
 [ 0  1  0]]
```
```python 
img = im_processing.cv_read('images/img_10.jpg') #load RGB defauly
gray = color_adjust.rgb2gray(img)
```





----
##### `gaussian_filter(img,kernel_size= 3 ,sigma=1,high_pass=False):::`	
Apply gaussian kernel to RGB numpy array 

- Input:
     - img:: Red, Green, Blue Image as Numpy array 
     - kernel_size:: square kernel 
     - sigma:: kernel variance 
     - high_pass:: Boolean returns img-guassian if true 
- Output:
     - RGB with gaussian applied 
```python 
img = im_processing.cv_read('images/img_10.jpg') #load RGB defauly
gray = kernel.gaussian_filter(img)
```




```python 

import image_processing as imp
from image_processing  import im_processing,kernel

img = imp.cv_read('images/img_9.jpg',RGB=True) #load RGB 

guassian = kernel.gaussian_filter(img,kernel_size= 3 ,sigma=1) #guassian filter 

edge = kernel.edge_filter(img) #simple fast edge filter 

high_pass= edge.high_pass()

schnarr= edge.schnarr_filter() #schnarr kernel 

sobel_x= edge.sobel_x() #sobel_x filter 

sobel_y= edge.sobel_y() #sobel_y filter 

laplacian = edge.laplacian()

sharp = kernel.sharpen(img) #sharpening class

enhance = sharp.edge_enhance() #simple edge enhancement 

sharpen = sharp.sharpen() #normal sharpen filted 

extreme = sharp.excessive() #excessive sharpening 

ims= [img,guassian,enhance,sharpen,extreme,high_pass,schnarr,sobel_x,sobel_y,laplacian]

titles= ["Original Image","Guassian Filter","Enhanced Img","Sharpened Img","Exessive Sharpening","High Pass Edge Filter","Schnarr Edge Filter","sobel_x Edge Filter","sobel_y Edge Filter","Laplacian Edge Filter"]

imp.im_subplot(ims,shape=[3,4],titles=titles,suptitle="Some Tools in Kernel Lib") #plot img subplot for comparison 
```

<p align="center"> 
<img src="https://github.com/eddymina/image-processing-toolkit/blob/master/images/kernel_ims.png">
</p>