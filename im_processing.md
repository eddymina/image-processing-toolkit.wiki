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


[[https://github.com/eddymina/image-processing-toolkit/blob/master/images/im_processing_tools.png|alt=octocat]]

