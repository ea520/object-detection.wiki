# Object detection wiki
## The following flow chart shows, at a high level, how the objects are recognised and tracked
![flow-chart](https://user-images.githubusercontent.com/57594552/197348006-8ed9f27e-5ef6-4b63-9776-6c55c3a356c4.jpg)
|Symbol|Meaning|
|-----|------|
| $t$ | time |
| $u,v$ | object centre in image coordinates |
| $\sigma_u^2, \sigma_v^2$ | expected square error in where the object centre is |
| $\mathbf{p}$ | estimate of the probabilities the object belongs to each class |
| $x_d,y_d,z_d$ | The coordinates of the point relative to the depth camera |
| $\mathbf{\Sigma_c}$ | The covariance matrix of the point in question relative to the depth camera |
| $x_w,y_w,z_w$ | The coordinates of the point relative to the world|
| $\mathbf{\Sigma_c}$ | The covariance matrix of the point in question relative to the world |


## Object Detector
### Training
* Find a large dataset of images (preferably labelled)
* Add images to the dataset if necessary
* Label the images/verify the images are labelled accurately
* Train using YOLOv5n/YOLOv7-tiny (640 x 480)
* Export the model as ONNX
* Convert the ONNX file to OpenVINO format using the OpenVINO model optimiser.

### Using the models
Use OpenCV C++ to read the model efficiently using the iGPU.

### Testing
TODO
### Estimating the error in the object centre
Use the validation dataset. Plot the squared error in the centre as a function of the width and height of the
bounding box for each class. Check whether the error is constant or whether it varies with width and height.

If it varies with width and height find am estimate for $\sigma_w^2(w)$ and $\sigma_h^2(h)$

### Estimating the class probabilities
TODO

## Deprojection
### Finding the position relative to the camera
Realsense API has a function to do just that.
### Estimating the covariance

The set of transformations from pixels to world coordinates are as follows:


$(u,v) \rightarrow (u,v,d) \rightarrow (x_c, y_c, z_c)$

The first transformation is reading the depth value. If there is a small error $(\delta u,\delta v)$ in where
the centre of the object is, and there's a small measurement noise in the depth $\delta d$. What is the error $\delta d'$
that factors in both the depth error and the position error (if a wall is very slanted, small changes in $u$ could result in large changes in $d'$)?

$$(\delta u,\delta v,\delta d') \approx (\delta u,\delta v,\dfrac{\partial d}{\partial u} \delta u + \dfrac{\partial d}{\partial v} \delta v + \delta d)$$

$$
  \begin{pmatrix}
    \delta u \\
 \delta v \\ 
\delta d'
  \end{pmatrix} \approx \begin{pmatrix}
    1                            & 0                           & 0 \\
    0                            & 1                           & 0 \\
    0.5(d(u + 1,v) - d(u - 1,v)) & 0.5(d(u,v + 1) - d(u,v - 1) & 1
  \end{pmatrix}
  \begin{pmatrix}
    \delta u \\ 
\delta v \\ 
\delta d
  \end{pmatrix} = 
\mathbf{J_1} \begin{pmatrix}
                      \delta u \\
 \delta v \\ 
\delta d
                    \end{pmatrix}
$$

So the covariance matrix of $(u,v,d')$ is $\mathbf{J_1} \Sigma_1 \mathbf{J_1}^T = \Sigma_{2}$ 
where $\Sigma_{1} = \mathrm{diag}(\sigma^2_u, \sigma^2_v, \sigma^2_d$)

The function is non-linear so linearisation will need to be used again.
Lastly the errors going from $(\delta u,\delta v,\delta d')$ to $\delta x_c,\delta y_c,\delta z_c$ need to be calculated.

There realsense API has a function $(x_c, y_c, z_c) = f(u,v,d)$. 
The Jacobian matrix $\mathbf{J_2}$ can be calculated using this function.

$$
  \begin{pmatrix}
    \delta x_c \\ 
\delta y_c\\
\delta z_c
  \end{pmatrix} \approx 
  \mathbf{J_2}  \begin{pmatrix}
    \delta u \\
 \delta v \\
 \delta d'
  \end{pmatrix} 
$$

The covariance of $(x_c, y_c, z_c)$ is therefore
$\Sigma_{c} = \mathbf{J_2} \Sigma_{2} \mathbf{J_2}^T$ =
$\mathbf{J_2} \mathbf{J_1} \Sigma_{1} \mathbf{J_1}^T \mathbf{J_2}^T$



## World transformation
### Finding the position relative to the world
The depth and tracking camera are rigidly connected so a
translation $\mathbf{t}_0$ and rotation \mathbf{Q_0} are required  to convert between the coordinate frames. Once the 
point is located relative to the tracking camera, there is a further rotation $\mathbf{Q}$ and translation $\mathbf{t}$ of the tracking
camera in the world.

$\mathbf{x}_w = \mathbf{Q} (\mathbf{Q_0} \mathbf{x}_w + \mathbf{t}_0) + \mathbf{t}$

Where $\mathbf{Q_0}$ and $\mathbf{t}_0$ are a function of the geometry of the mount and $\mathbf{Q}$ and $\mathbf{t}$ are a function
of the camera's pose.

The final covariance is therefore 

$\mathbf{R} = \mathbf{Q}\mathbf{Q_0}\Sigma_c\mathbf{Q_0}^T\mathbf{Q}^T$
You could add a position noise term as well if the tracking camera is noisy. This would be
useful if the measurements tend to drift. I'm not aware of a way to model the uncertainty in the
orientation.