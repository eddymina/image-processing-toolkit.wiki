### im_processing
General day to day numpy based image manipulation techniques (this is growing
)


`cv_read(file_path)::`

```python
import image_processing as imp 
from image_processing  import im_processing,color_adjust #general image processing 
import matplotlib.pyplot as plt

img = imp.im_processing.cv_read('images/img_10.jpg') #load RGB 

```

`plot_grey(im)`::

`cv_plot(img,title= ' ')`::

`plot_hist(gray)`::

`hist_density(gray,thresh=128)`::

`im_subplot(ims,shape=None,titles=None,cmap= 'gray')`

`zoom_dup(img,factor=2)`

`cut(img,thresh=90)`

`resize(image, width = None, height = None, inter = cv2.INTER_AREA)`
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

