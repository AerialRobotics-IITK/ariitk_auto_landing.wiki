## Difference b/w Pose Estimation and Tracking -

* In Tracking , we try to hover over the husky using its odometry.
* In Pose Estimation , we try to hover over the husky by detecting its position using openCV.

## Basic Concept of Pose Estimation
* In pose estimation , we have pixel coordinates of husky and we want to find the global coordinates of husky.

![Pose_estimation](images/pose_estimation.png "Pose_Estimation")

##   Basically , we need four matrices to get global coordinates - 
* **InvcameraMatrix** - As we are converting pixel coordinates to global coordinates. To get camera matrix in rotors_simulator ,run -
` rostopic echo /firefly/camera_front/camera_info`
* **ScaleUpMatrix** - This matrix is used to scale x,y,z coordinates to right proportions.
* **CameraToQuadMatrix** - This matrix is used to align camera axes along quad axes.
* **QuadOrientationMatrix** - This matrix is used to align quad axes along world frame axis.

***

 * CameraToQuadMatrix & QuadOrientationMatrix are basically  3*3 rotation matrices.  <br/>
 * Translational vector is just a simple shift of origin of the quad coordinate system to global world coordinates.

