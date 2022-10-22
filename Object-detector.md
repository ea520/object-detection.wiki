# Object Detector
## Training
* Find a large dataset of images (preferably labelled)
* Add images to the dataset if necessary
* Label the images/verify the images are labelled accurately
* Train using YOLOv5n/YOLOv7-tiny (640 x 480)
* Export the model as ONNX
* Convert the ONNX file to OpenVINO format using the OpenVINO model optimiser.

## Using the models
Use OpenCV C++ to read the model efficiently using the iGPU.

## Testing
TODO
## Estimating the error in the object centre
Use the validation dataset. Plot the squared error in the centre as a function of the width and height of the
bounding box for each class. Check whether the error is constant or whether it varies with width and height.

If it varies with width and height find am estimate for $\sigma_w^2(w)$ and $\sigma_h^2(h)$

## Estimating the class probabilities
TODO