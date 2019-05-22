#Open Source Computer Vision Library

## 1. In short
under BSD licence -> free.  
written in C/C++.  
able to take advantage of multicore processing.  
interface in C++, Python and Java.  
supports Windows, Linux, Mac OS, iOS and Android.  

source: http://cs.brown.edu/courses/cs143/  

> Computer vision can be defined as “the theory and technology for building
> artificial systems that obtain information from images or multi-dimensional
> data.”  

Object recognition can be subdivided into three varieties:  
- object classification: several previously learned objects to be able to
        recognize in an image
- identification: is the recognition of a specific instance of an object
- detection: identify that there’s an object in an image

## 2. Image signal
Image signal: an image is a certain RGB value for a couple x and y given.  
Filter (like gaussian smoothing) is processed by applying a fonction on these
values.

Among filtering:
- 2D Correlation: h(m, n) = sum(k, l, f(k, l) * I(m + k, n + l))
- 2D Convolution: h(m, n) = sum(k, l, f(k, l) * I(m - k, n -l ))

Convolution is the same as correlation with a 180° rotated filter kernel.  

Convolution is the basic operation in Convolutional Neural Networks.  

Sampling and anti-aliasing using frequency.  
Sampling can be done using Fourier transforms.  
Fourier principle: any signal can be rewritten as a weighted sum of sines and
cosines of different frequencies.  
While sampling an image with FT, we discover most of the information is
contained in the phase.  

The Fourier transform of the convolution of two functions is the product of
their Fourier transforms:  
```F[g * h] = F[g] . F[h]```  
Convolution in spatial domain is equivalent to multiplication in frequency domain:  
```g * h = F^-1[F[g] . F[h]]```  

In conclusion, filtering in the frequency domain can be faster than in the
spatial domain. It requires converting to the Fourier domain both image and
filter, multiply their decomposition and convert it back to the spatial domain
with the inverse Fourier.  

## 3. Edge detection
An edge is a place of rapid change in the image intensity function.  
Problem: the noise (difference between two neighbours) of an image make it
difficult to detect -> apply a smooth filter first.  

Smoothed derivative removes noise, but blurs edge.  
Also finds edges at different “scales”.  

Criteria for a good edges detector:
- it should return every real edges, ignoring noise
- it should be as close as possible to the real edge
- it should return one point for each point of the real edge

The most popular today is the canny edge detector: step edges corrupted by
additive Gaussian noise.  

Feature/interest/key points are repeatable and distinctive, IE invariant to
image transformation (brightness, illumination, translation, rotation...).  
It is based on corner detection.  

From these points, we do extract feature descriptor as a vector.  
Then we are able to find matching area between two images by comparing the
distance between two vectors.  

## 4. Machine Learning
> Intends to learn from and make predictions on data.

When learning is not supervised, it deals with clustering and dimensionality
reduction.  
When supervised, it deals with classification and regression.  
A classifier is a function f which takes an image x and compute a label y.  
```f(x) = y```  
Given a training set of labeled examples {(x1,y1),...,(xN,yN)}, apply f to an
unseen test example xU and output the predicted value yU to classify xU.  
Find in the classifier, the nearest neighbour from the test value. In order to
do this, we must compute a linear function which separate classes.  

## 5. Face detection with Haar Cascades
It is a machine learning based approach where a cascade function is trained from
a lot of positive and negative images.  
From the training are extracted features.  
Each feature is a single value obtained by sum of pixels below a certain mask
(edge, line and four rectangle, ie the Haar features). The size of the tested
rectangle (feature) increases from 4 pixels.  
It is then used to detect objects in other images.  
This method is called cascade because the number of features increases with the
current stage of detection.
