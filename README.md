

1) Module Installation
The first cell installs any neccessary Python Packages required for the project. 

2) Imports
The second cell mport all required libraries. 


3) Load Data 
THis section loads the selected aerial image , using OpenCV. 

4) Preprocessing 
The preprocessing cell converts the image to grayscale
    a) the image is blurred using a Gaussian filter to reduce noise 
    b) the image is then sharpened to annunciate edges and boundaries

Baseline Forest Classification 
-  contains two methods to determine forest vs non forest pixels in an uploaded photo.  
Method 1) 

The first method utilizes thresholding ( Otsu's method) to find an optimal threshold. Then it categorizes the pixels in the image into non-forest and forest pixels by labeling pixels darker than the threshold as forest, and pixels lighter than the threshold  as non forest. 
Method 2) 
The second method utilizes K-Means Clustering whichs  groups the pixels into a clusters based on similarity.In this program it chooses 2 clusters ( non forest and forest), it randomly initalizes cluster centers and assigns each pixel to the closest center ( based on their intensities; darker being forest and lighter being non-forest) and repeats this until the centers stop  signitficantly changing. 


Machine Learning Classifier 
    A Random Forest Classifier is trained using the manually labeled pixel intensities , the model is then used to classify all the pixels in the image, producing a pixel map in which green = forest , and white = non-forest.

Outputs 
    This project displays 
    a) the original image 
    b) the preprocessed image
    c) the thresholding result 
    d) the canny edge result (for comparison) 
    e) the k-means result
    f) the Random Forest Classifier Report 
    g) the Random Forest Classified Image 