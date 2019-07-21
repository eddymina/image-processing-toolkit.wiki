### im_processing
General day to day numpy based image manipulation techniques (this is growing)

```python
import image_processing as imp
from image_processing  import im_processing
```
----
##### `cv_read(file_path,color_scale='RGB')::`	
Read jpg, jpeg, png image file paths. Can be read as RGB or default openCV read as BGR img. 

- Input:
     - file_path:: path to img file 
     - Color Scale:: default 'RGB'. All scales ==  ['RGB','BGR','YIQ','GRAY']  
        - (Red, Green, Blue) | (Blue, Green, Red) | (Blue, Green, Red) | [YIQ](https://en.wikipedia.org/wiki/YIQ) | (Greyscale)  

- Output:
     - image (np.array)
```python 
img = im_processing.cv_read('images/img_10.jpg') #load RGB
```

---
##### `plot_grey(im,title=None,xlabel=None,ylabel=None,convert_RGB=False)`::	
Simple matplotlib based image plotter. Takes in simple matplotlib args and plots grays and colored images easier without having to specify color maps. 

- Input:
     - im:: RGB image (np.array)
     - title:: image title
     - xlabel:: image xaxis label
     - ylabel:: image yaxis label
     - convert_RGB:: convert input image to matplotlib R,G,B format (otherwise image has blueish tint)

- Output:
     - image plot
     - example: 
```python
img = im_processing.cv_read('images/img_10.jpg') #load RGB
img = im_processing.plot_grey(img) #plot img 
```
           
---
##### `cv_plot(img,title= ' ',convert_BGR=False)`::	
Simple cv based image plotter. Plots grays and colored images easier without having to specify. 

- Input:
     - im:: BGR image (np.array)
     - title:: image title
     - convert_BGR:: convert input image to openCV B,G,R format (otherwise image has blueish tint)

- Output:
     - image plot
```python
img = imp.im_processing.cv_read('images/img_10.jpg') #load RGB
img = imp.im_processing.cv_plot(img) #plot img
```
---
##### `plot_hist(gray,hist_density_thresh=None,show=True)`::	
Generates an image histogram pixel intensities. An shows ratio of images above thresh. 

- Input:
     - im:: gray scaled image (np.array). Colored images are automatically gray scaled 
     - hist_density_thresh:: None. Else int in range [0, 255] that shows desired threshold
     - show:: show plot 

- Output:
     - histogram plot 
```python
img = imp.im_processing.cv_read('images/img_10.jpg',color_scale='GRAY') #load RGB
img = im_processing.plot_hist(img,hist_density_thresh=128) #plot hist
```
[[https://github.com/eddymina/image-processing-toolkit/blob/master/images/histogram.png|alt=octocat]]
---
##### `im_subplot(ims,shape=None,titles=None,cmap= 'gray',suptitle=None,plot=True)`::	
Basic Image Subplotting Function. 

- Input:
     - ims:: list of images (np.array). 
     - shape:: list of len 2 ie [1,2] is a subplot of one row 2 cols. Default = [1,len(ims)]
     - titles:: images titles (optional)
     - cmap:: default gray. Allows colors and grays to plot easier 
     - suptitle:: overhead title for all plots  
     - plot:: True --> show plot 

- Output:
     - im subplot 
```python
img1 = im_processing.cv_read('images/img_1.jpg',color_scale='GRAY') #load GRAY
img10 = im_processing.cv_read('images/img_10.jpg',color_scale='RGB') #load RGB
im_processing.im_subplot(ims=[img1,img10],shape=[1,2], titles=['img1 gray','img10 colored'])
```

---
##### `resize(image, width = None, height = None, inter = cv2.INTER_AREA)`::	
Image Resizing Functon 

- Input:
     - image:: image (np.array). 
     - width:: desired new width 
     - height:: desired new width 
     - inter:: interpolaton method (default cv2.INTER_AREA)

***Function works based on height and width ratio***

width/height = image.shape[0]/image.shape[1]

- Therefore if width == None:
    - width = image.shape[0]/image.shape[1] * height 
- Else if height == None:
    - height = width/(image.shape[0]/image.shape[1])

- Output:
     - resized image (np.array)
```python
>> img = im_processing.cv_read('images/img_1.jpg') #load RGB
>> print(img.shape)
(491, 640, 3)
>> print(im_processing.resize(img,height=100).shape)
(100, 130, 3)
```

---
##### `crop(img, x_left=0,x_right=0,y_bot=0,y_up=0)`::	
Crop an image

- Input:
     - img:: image (np.array). 
     - x_left:: (int) how much to cut in from left to right along x axis 
     - x_right:: (int) how much to cut in from right to left along x axis     
     - y_bot:: (int) how much to cut in from bottom to top along y axis   
     - y_up:: (int) how much to cut in from top to bottom along y axis 
  
- Output:
     - cropped image (np.array)
```python
>> img = im_processing.cv_read('images/img_1.jpg') #load RGB
>> print(img.shape)
(491, 640, 3)
>> print(im_processing.crop(img, x_left=100,y_bot=100).shape)
(391, 540, 3)
```
---
##### `pad_with(img, pad_len=2, val=10)`::	
Pad image with set pad length and value 

- Input:
     - img:: color/gray image (np.array) 
     - pad_len:: (int) thickness of padding (0 will just return the image)
     - val:: (int) value of padding 
  
- Output:
     - padded image (np.array)
```python
>> img = im_processing.cv_read('images/img_1.jpg') #load RGB
>> print(img.shape)
(491, 640, 3)
>> print(im_processing.pad_with(img, pad_len=10, val=0).shape)#zero padding 
(511, 660, 3)
```

### Putting it together 

```python
import image_processing as imp 
from image_processing  import im_processing,color_adjust #general image processing 
import matplotlib.pyplot as plt

img = imp.cv_read('images/img_10.jpg',RGB=True) #load RGB 

gray= color_adjust.rgb2gray(img) #gray scale 

padded= im_processing.pad_with(gray,pad_len=100,val=128) #pad img with set length and vals (works for colors as well)

zoomed = im_processing.zoom_dup(img,factor=2) #simple zoom by pixel duplication (only ints)

cut = im_processing.cut(img,thresh=128) #vals < thresh = 0 (black) :: vals > thresh = 255 (white)

resized= im_processing.resize(img,img.shape[0]//2,img.shape[1]//2) #reshape image given desired size 

cropped = im_processing.crop(img,x_left=100,x_right=0,y_bot=100,y_up=0) #crop img 

ims= [img,gray,padded,zoomed,cut, resized, cropped]

titles= ["Original Image","Gray Scaled","Padded","Zoomed by Duplication","Thresholded", 
"Resized (1/2)","Cropped"]


imp.im_subplot(ims,shape=[3,3],titles=titles,suptitle="Some Tools in Image Processing Lib") #plot img subplot for comparison 
```

[[https://github.com/eddymina/image-processing-toolkit/blob/master/images/im_processing_tools.png|alt=octocat]]

