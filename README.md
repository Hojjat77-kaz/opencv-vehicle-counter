# Vehicle Detection and Counting with OpenCV

A computer vision project that detects, tracks, and counts vehicles in video streams using OpenCV.

## Features

* Background subtraction using MOG2
* Foreground segmentation
* Morphological filtering for noise removal
* Contour-based vehicle detection
* Vehicle localization using bounding boxes
* Centroid calculation using image moments
* Simple centroid-based object tracking
* Vehicle counting using a virtual counting line

## Technologies Used

* Python
* OpenCV
* NumPy

## Processing Pipeline

1. Read video frames
2. Apply MOG2 background subtraction
3. Remove noise using morphological operations
4. Detect moving objects with contours
5. Filter small contours by area
6. Compute object centroids
7. Assign IDs using centroid tracking
8. Detect line crossing events
9. Count vehicles
10. Display tracking and counting results

## Concepts Practiced

* Video Processing
* Background Subtraction
* Contour Detection
* Morphological Operations
* Object Tracking
* Centroid Tracking
* Vehicle Counting
* Motion Analysis

## Example Output

Vehicle ID: 1

Vehicle ID: 2

Vehicle ID: 3

Total Vehicles Counted: 27

## Future Improvements

* Direction-based counting
* Two-way traffic counting
* Kalman Filter tracking
* SORT tracking algorithm
* Real-time webcam support
* Vehicle speed estimation
* Vehicle classification (car, bus, truck)

## What I Learned

This project helped me understand:

* How background subtraction isolates moving objects
* How contours represent detected vehicles
* How object centroids can be used for tracking
* How IDs are assigned across video frames
* How virtual lines can be used for vehicle counting
* How multiple computer vision techniques can be combined into a complete traffic analysis pipeline
