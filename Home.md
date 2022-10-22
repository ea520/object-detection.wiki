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
