
# Getting started with images 

### Load some helpful packages: cv2 and skimage (new)


```python
import matplotlib.pyplot as plt 
from skimage import data
import numpy as np
import cv2 as cv
coffee = data.coffee()
coins = data.coins()
```


```python
## Simplify ploting 

def plot_grey(im):
    plt.imshow(im,cmap='gray')
    
def im_subplot(ims,shape,titles=None):
    
    if titles == None:
        titles =[str(" ") for i in range(len(ims))]
    for i,im in enumerate(ims): 
        i+=1
        ct= shape[0]*100 + shape[1]*10 + i
        plt.subplot(ct)
        plt.title(titles[i-1])
        plot_grey(im)
```

### What are Images? 

- Effectively 2D Signal $f(x,y)$ vs $f(x)$ for a 1D signal
- Generally range from 0 --> 255
- Lets show this 

### Create fake image with random int pixel values:


```python
spec= np.array(list(range(0,255))).reshape((15,17))
plot_grey(spec)
plt.title('Grey Scale "Spectrum"')
```


![png](https://github.com/eddymina/image-processing-toolkit/blob/master/images/intro_ims/output_5_1.png)


### Color in images?

Black Pixel = 0 

Grey Pixel = $\frac{2^{bpp}}{2}$ ~ 127/128

White Pixel = $2^{bpp}$ where bpp = bites per pixel (8 in this case) and thus white == 255

#of bits of image = #rows x #columns x #bpp
#of bytes of image = #rows x #columns
#of kilobytes of image = #rows x #columns x #bpp/1024

--- 

#### We can add color by including another dimension with 3 layers representing the magnitude of color (RGB)


```python
plt.figure(figsize=(12,10))
size=100
dumb_image, dumb_image_color= np.random.randint(low=0,high=255, size=(size, size)), np.random.randint(low=0,high=255, size=(size, size,3))

titles = ['Image shape:{}'.format(dumb_image.shape),'Color Image shape:{}'.format(dumb_image_color.shape) ]                           
im_subplot([dumb_image,dumb_image_color],shape=[1,2],titles=titles)

```


![png](https://github.com/eddymina/image-processing-toolkit/blob/master/images/intro_ims/output_7_0.png)


### Other Colors 

8 bits for R , 8 bits for G , 8 bits for B == 24 Bits 

RED: [255,0,0] :: `plt.imshow(np.array([255,0,0]).reshape(1,1,3))`

GREEN: [0,255,0] :: `plt.imshow(np.array([0,255,0]).reshape(1,1,3))`

BLUE: [0,0,255] :: `plt.imshow(np.array([0,0,255]).reshape(1,1,3))`'

GREY: [128,128,128] :: `plt.imshow(np.array([128,128,128]).reshape(1,1,3))`'





### Isolating Colors 


```python
import warnings

def color_isolation(img,return_colors=False):  
    """
    Takes in an image and isolates it into 
    R,G,B color counter parts. 
    
    """
    
    dim = np.zeros(img.shape[0:2]).astype(int)
    if len(img.shape)==2:
        R,G,B= img,img,img
        warnings.warn("Image should have 3 dims including color channels")
    else:
        R,G,B=img[:,:,0],img[:,:,1],img[:,:,2]
        
    plt.figure(figsize=(12,10))
    
    im_subplot([np.stack((R,dim,dim), axis=2),np.stack((dim,G,dim), axis=2),
                np.stack((dim,dim,B), axis=2)],shape=[1,3], 
               titles=['R','G','B'] )

    if return_colors==True:
        return R,G,B
    
color_isolation(data.immunohistochemistry())


```


![png](https://github.com/eddymina/image-processing-toolkit/blob/master/images/intro_ims/output_10_0.png)


## Converting from RGB --> Grey Scale 

Method 1: Averaging the Channels? 
- Doesn't work because 33% of Red,	33% of Green, 33% of Blue does not consider wavelength intensity
- Red (~ 665nm) + Green (~540nm) + Blue (~470nm)

Method 2: "Luminosity method"

- New grayscale image = ( (0.3 * R) + (0.59 * G) + (0.11 * B) ).


```python
def rgb2gray(rgb):
    r, g, b = rgb[:,:,0], rgb[:,:,1], rgb[:,:,2]
    gray = 0.2989 * r + 0.5870 * g + 0.1140 * b
    return gray



plt.figure(figsize=(10,20))
titles= ['Image Shape: {}'.format(coffee.shape),'Image Shape: {}'.format(rgb2gray(coffee).shape)]
im_subplot([coffee,rgb2gray(coffee)],shape=[1,2], titles=titles)
plt.show()

```


![png](https://github.com/eddymina/image-processing-toolkit/blob/master/images/intro_ims/output_12_0.png)



```python
image =data.checkerboard().astype(float)
from scipy.ndimage.filters import convolve
kernel = np.array([[0,-1,0],[-1,5,-1],[0,-1,0]])

def convolve2d(image, kernel):
    m, n = kernel.shape
    if (m == n):
        y, x = image.shape
        y = y - m + 1
        x = x - m + 1
        new_image = np.zeros((y,x))
        for i in range(y):
            for j in range(x):
                new_image[i][j] = np.sum(image[i:i+m, j:j+m]*kernel) 
    return new_image

np.array_equal(convolve2d(image, kernel),convolve(image, kernel))
```


```python
%%time
convolve(image, kernel)
```

    CPU times: user 1.06 ms, sys: 466 µs, total: 1.52 ms
    Wall time: 675 µs


```python
%%time
convolve2d(image, kernel)
```

    CPU times: user 214 ms, sys: 1.51 ms, total: 216 ms
    Wall time: 215 ms

## Image Zoom 

### Simple zoom by duplicating the number of pixels 


```python
plt.figure(figsize=(10,10))

def zoom_dup(x,factor=2):
    x= np.repeat(x, factor, axis=1)
    x= np.repeat(x, factor, axis=0)
    return x

immuno = data.immunohistochemistry()
zoom =4 
zoomed_im= zoom_dup(immuno,factor=zoom)
titles=['Original:: size {}'.format(immuno.shape),
      'Zoom {}x:: size {}'.format(zoom,zoomed_im.shape)]
im_subplot([immuno,zoomed_im],
          shape=[1,2],titles=titles )

plt.xlim(0,500)
plt.ylim(500,0)
plt.show()
```


![png](https://github.com/eddymina/image-processing-toolkit/blob/master/images/intro_ims/output_18_0.png)


## Image Resolution 

Clarity of image != Number of pixels 
Clarity of image = Number of pixels/inch (fixed unit) 

Looking at the zoomed image above, although the image is zoomed and is a larger image, it is less clear than its counter part (in a 500 x 500 pixel range) 

PPI:: On a phone #DIAG PIXELS / DIAG LEN
DPI:: (printers) 

## Grey Level Resolution 

number of bits per pixel (BPP)

BPP = depth of color (see above - generally 8 bits w range 0--255)
(Can be understood as 256 different shades of grey) 





```python
def grey_level_adjust(img,grey_levels):
    """
    color_range= 2^(#bits)
    Adjust grey scale color 
    """
    grey_levels-=255
    grey_levels=abs(grey_levels)

    return (img/grey_levels).astype(int)*grey_levels
```


```python
plt.subplot(121)
plt.title('max pixel={}'.format(np.max(data.moon())))
plt.imshow(data.moon(),cmap='gray')

plt.subplot(122)
bit_adj= grey_level_adjust(data.moon(),200)
plt.title('max pixel={}'.format(np.max(bit_adj)))
plt.imshow(bit_adj,cmap='gray')
```


![png](https://github.com/eddymina/image-processing-toolkit/blob/master/images/intro_ims/output_21_1.png)


# Canny Edge Detection Algorithm 
### (for grey scaled images) 

1. Noise Reduction
2. Gradient Calculation 
3. Non-maximum Suppression 
4. Double Threshold 
5. Edge Tracking by Hysteresis 


## Noise Reduction 

Apply a gaussian blur to smooth an image 

```python
def gaussian_kernel(size, sigma=1):
    size = int(size) // 2
    x, y = np.mgrid[-size:size+1, -size:size+1]
    normal = 1 / (2.0 * np.pi * sigma**2)
    g =  np.exp(-((x**2 + y**2) / (2.0*sigma**2))) * normal
    return g

coffee_gray= rgb2gray(data.coffee())

```


```python
plt.figure(figsize=(20,20))
from scipy.ndimage.filters import convolve
smoothed = convolve(coffee_gray,gaussian_kernel(55,1))
im_subplot([coffee_gray,smoothed],[1,2])
```


![png](https://github.com/eddymina/image-processing-toolkit/blob/master/images/intro_ims/output_24_0.png)


## Gradient Calculation 

Detects edge intensity by calculating gradient of image 

Edge = change in pixel intensity 

Sobel Kernels --> Give Ix and Iy (derivatives of images with respect to x and y) 

$G = \sqrt{I_x^2 + I_y^2}$

$\Theta(x,y) = arctan(\frac{I_y}{I_x})$  (Tan = Opp/Adjacent)




```python
from scipy import ndimage

def sobel_filters(img):
    Kx = np.array([[-1, 0, 1], [-2, 0, 2], [-1, 0, 1]], np.float32)
    Ky = np.array([[1, 2, 1], [0, 0, 0], [-1, -2, -1]], np.float32)
    
    Ix = ndimage.filters.convolve(img, Kx)
    #convolve x kernel 
    Iy = ndimage.filters.convolve(img, Ky)
    #convolve y kernel 
    
    G = np.hypot(Ix, Iy) #SQRT of SUM of SQUARES
    G = G / G.max() * 255 #norm to 8 bit
    theta = np.arctan2(Iy, Ix)
    
    return (G, theta) #G is gradient matrix, and theta angle 

plot_grey(sobel_filters(smoothed)[0])
```


![png](https://github.com/eddymina/image-processing-toolkit/blob/master/images/intro_ims/output_26_0.png)


## Non-Maximum Suppresion 

Gradient intensity should be uniform --> All white pixels = 255 

*Thin Edges as well 

Go through all points on gradient intensity matrix 

NMS Algo:
* zeros matrix = (Gradient_Matrix shape) 
* get theta from theta matrix --> edge direction 
* if pixel in the same direction > than current --> set current == 0 



```python
def non_max_suppression(gradients, theta_matrix):
    M, N = gradients.shape
    Z = np.zeros((M,N), dtype=np.int32)# create zero matix 
    angle = theta_matrix * 180. / np.pi #convert to deg
    angle[angle < 0] += 180 #add 180 wherever angle (-)

    
    for i in range(1,M-1): #for all rows
        for j in range(1,N-1): #for all columns 
            try:
                q = 255
                r = 255
                
               #angle 0
                if (0 <= angle[i,j] < 22.5) or (157.5 <= angle[i,j] <= 180):
                    q = gradients[i, j+1]
                    r = gradients[i, j-1]
                #angle 45
                elif (22.5 <= angle[i,j] < 67.5):
                    q = gradients[i+1, j-1]
                    r = gradients[i-1, j+1]
                #angle 90
                elif (67.5 <= angle[i,j] < 112.5):
                    q = gradients[i+1, j]
                    r = gradients[i-1, j]
                #angle 135
                elif (112.5 <= angle[i,j] < 157.5):
                    q = gradients[i-1, j-1]
                    r = gradients[i+1, j+1]

                if (gradients[i,j] >= q) and (gradients[i,j] >= r):
                    Z[i,j] = gradients[i,j]
                else:
                    Z[i,j] = 0

            except IndexError as e:
                pass
    
    return Z
grads, thetas= sobel_filters(smoothed)

suppressed = non_max_suppression(grads, thetas)
plot_grey(suppressed)

```


![png](https://github.com/eddymina/image-processing-toolkit/blob/master/images/intro_ims/output_28_0.png)


## Double thresholding

Identify strong,weak, and irrelevant pixels 
* Strong = high intensity:: contributes to edge 
* Weak = Too small for possible edge 
* Irrelevant 

High Threshold and Low Threshold 

    > High = Relevant (Strong) 
    < Low = Irrelevant 
    Between = Weak 


```python

def threshold(img, lowThresholdRatio=0.05, highThresholdRatio=0.09):
    
    highThreshold = img.max() * highThresholdRatio;
    lowThreshold = highThreshold * lowThresholdRatio;
    
    M, N = img.shape
    res = np.zeros((M,N), dtype=np.int32) ##irrelevant is - 
    
    weak = np.int32(25)
    strong = np.int32(255)
    
    strong_i, strong_j = np.where(img >= highThreshold)
    zeros_i, zeros_j = np.where(img < lowThreshold)
    
    weak_i, weak_j = np.where((img <= highThreshold) & (img >= lowThreshold))
    
    res[strong_i, strong_j] = strong
    res[weak_i, weak_j] = weak
    
    return (res, weak, strong)

plot_grey(threshold(suppressed)[0])
```


![png](https://github.com/eddymina/image-processing-toolkit/blob/master/images/intro_ims/output_30_0.png)


## Hystersis 

Convert weak pixels to strong 

If there is s strong pixel near by weak, swtich weak to strong 



```python
def hysteresis(img, weak, strong=255):
    M, N = img.shape  
    for i in range(1, M-1):
        for j in range(1, N-1):
            if (img[i,j] == weak):
                try:
                    if ((img[i+1, j-1] == strong) or (img[i+1, j] == strong) or (img[i+1, j+1] == strong)
                        or (img[i, j-1] == strong) or (img[i, j+1] == strong)
                        or (img[i-1, j-1] == strong) or (img[i-1, j] == strong) or (img[i-1, j+1] == strong)):
                        img[i, j] = strong
                    else:
                        img[i, j] = 0
                except IndexError as e:
                    pass
    return img

plot_grey(hysteresis(threshold(suppressed)[0],weak=25.0))


```


![png](https://github.com/eddymina/image-processing-toolkit/blob/master/images/intro_ims/output_32_0.png)

