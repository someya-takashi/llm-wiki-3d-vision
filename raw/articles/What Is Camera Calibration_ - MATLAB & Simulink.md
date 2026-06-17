---
title: "What Is Camera Calibration? - MATLAB & Simulink"
source: "https://www.mathworks.com/help/vision/ug/camera-calibration.html"
author:
published:
created: 2026-06-17
description: "Estimate the parameters of a lens and image sensor of an image or video camera."
tags:
  - "clippings"
---
## What Is Camera Calibration?

*Geometric camera calibration*, also referred to as *camera resectioning*, estimates the parameters of a lens and image sensor of an image or video camera. You can use these parameters to correct for lens distortion, measure the size of an object in world units, or determine the location of the camera in the scene. These tasks are used in applications such as machine vision to detect and measure objects. They are also used in robotics, for navigation systems, and 3-D scene reconstruction.

Examples of what you can do after calibrating your camera:

![Examples](https://www.mathworks.com/help/vision/ug/calibrationapplications.jpg)

Camera parameters include intrinsics, extrinsics, and distortion coefficients. To estimate the camera parameters, you need to have 3-D world points and their corresponding 2-D image points. You can get these correspondences using multiple images of a calibration pattern, such as a checkerboard. Using the correspondences, you can solve for the camera parameters. After you calibrate a camera, to evaluate the accuracy of the estimated parameters, you can:

- Plot the relative locations of the camera and the calibration pattern
- Calculate the reprojection errors.
- Calculate the parameter estimation errors.

Use the [Camera Calibrator](https://www.mathworks.com/help/vision/ref/cameracalibrator-app.html) to perform camera calibration and evaluate the accuracy of the estimated parameters.

### Camera Models

The Computer Vision Toolbox™ contains calibration algorithms for the pinhole camera model and the fisheye camera model. You can use the fisheye model with cameras up to a field of view (FOV) of 195 degrees.

The pinhole calibration algorithm is based on the model proposed by Jean-Yves Bouguet [^3]. The model includes, the pinhole camera model [^1] and lens distortion [^2].The pinhole camera model does not account for lens distortion because an ideal pinhole camera does not have a lens. To accurately represent a real camera, the full camera model used by the algorithm includes the radial and tangential lens distortion.

Because of the extreme distortion a fisheye lens produces, the pinhole model cannot model a fisheye camera. For details on camera calibration using the fisheye model, see [Fisheye Calibration Basics](https://www.mathworks.com/help/vision/ug/fisheye-calibration-basics.html).

### Pinhole Camera Model

A pinhole camera is a simple camera without a lens and with a single small aperture. Light rays pass through the aperture and project an inverted image on the opposite side of the camera. Think of the virtual image plane as being in front of the camera and containing the upright image of the scene.

![Labeled pinhole camera showing image of tree as 2-D image, image plane, focal point (the pinhole), the virtual plane in front of the camera, and the 3-D object beyond that. Also, the focal length is labeled from the 2-D image in camera to the pinhole and showing that same distance to image plane.](https://www.mathworks.com/help/vision/ug/camera-calibration-focal-point.png)

The pinhole camera parameters are represented in a 3-by-4 matrix called the *camera matrix*. This matrix maps the 3-D world scene into the image plane. The calibration algorithm calculates the camera matrix using the extrinsic and intrinsic parameters. The extrinsic parameters represent the location of the camera in the 3-D scene. The intrinsic parameters represent the optical center and focal length of the camera.

![Matrix operations showing w, (the scale factor) times the column vector x,y,1 (the image points) equal to P times times the column vector x,y,z,1 (the world points). Also, P, (the camera matrix) equal to K, (the intrinsics matrix) times the row vector R, t,(the extrinsics, rotation and translation).](https://www.mathworks.com/help/vision/ug/calibration-cameramatrix.png)

The world points are transformed to camera coordinates using the extrinsic parameters. The camera coordinates are mapped into the image plane using the intrinsics parameters.

![World to camera to image, line of site showing that extrinsic vector [Rt] used for world to camera transformation, and intrinsics K is used for the camera to image transformation.](https://www.mathworks.com/help/vision/ug/calibration-cameramodel-coords.png)

### Camera Calibration Parameters

The calibration algorithm calculates the camera matrix using the extrinsic and intrinsic parameters. The extrinsic parameters represent a rigid transformation from 3-D world coordinate system to the 3-D camera’s coordinate system. The intrinsic parameters represent a projective transformation from the 3-D camera’s coordinates into the 2-D image coordinates.

#### Extrinsic Parameters

The extrinsic parameters consist of a rotation, *R*, and a translation, *t*. The origin of the camera’s coordinate system is at its optical center and its *x-* and *y-* axis define the image plane.

#### Intrinsic Parameters

The intrinsic parameters include the focal length, the optical center, also known as the *principal point*, and the skew coefficient. The camera intrinsic matrix, *K*, is defined as:

⎡

⎢

⎢

⎢

⎣

f

x

0

0

s

f

y

0

c

x

c

y

1

⎤

⎥

⎥

⎥

⎦

The pixel skew is defined as:

![](https://www.mathworks.com/help/vision/ug/calibration_skew.png)

\[

c

x

c

y

\] — Optical center (the principal point), in pixels.(

f

x

,

f

y

) — Focal length in pixels.  
f

x

\=F/p

x

  
f

y

\=F/p

y

  
F — Focal length in world units, typically expressed in millimeters.  
(

p

x

,

p

y

) — Size of the pixel in world units.s — Skew coefficient, which is non-zero if the image axes are not perpendicular.  
s=f

x

tanα

### Distortion in Camera Calibration

The camera matrix does not account for lens distortion because an ideal pinhole camera does not have a lens. To accurately represent a real camera, the camera model includes the radial and tangential lens distortion.

Some camera calibration models use up to 15 distortion coefficients to model more complex lens distortions. The camera model described on this page uses 5 distortion coefficients. Most camera lenses can be modeled using 5 distortion coefficients. For fisheye lenses, use the Scaramuzza model [Intrinsic Parameters](https://www.mathworks.com/help/vision/ug/fisheye-calibration-basics.html#mw_56c36d8b-0c51-4aaa-a733-a29847445f9d).

#### Radial Distortion

Radial distortion occurs when light rays bend more near the edges of a lens than they do at its optical center. The smaller the lens, the greater the distortion.

![Three grids that each represent a type of distortion. One with pincushion distortion (positive radial displacement), one with no distortion, and one with barrel distortion (negative radial displacement)](https://www.mathworks.com/help/vision/ug/calibration-radialdistortion-outline.png)

The radial distortion coefficients model this type of distortion. The distorted points are denoted as (*x* <sub>distorted</sub>, *y* <sub>distorted</sub>):

*x* <sub>distorted</sub> = *x* (1 + *k* <sub>1</sub> \* *r* <sup>2</sup> + *k* <sub>2</sub> \* *r* <sup>4</sup> + *k* <sub>3</sub> \* *r* <sup>6</sup>)

*y* <sub>distorted</sub> = *y* (1 + *k* <sub>1</sub> \* *r* <sup>2</sup> + *k* <sub>2</sub> \* *r* <sup>4</sup> + *k* <sub>3</sub> \* *r* <sup>6</sup>)

- *x*, *y* — Undistorted pixel locations. *x* and *y* are in normalized image coordinates. Normalized image coordinates are calculated from pixel coordinates by translating to the optical center and dividing by the focal length in pixels. Thus, *x* and *y* are dimensionless.
- *k* <sub>1</sub>, *k* <sub>2</sub>, and *k* <sub>3</sub> — Radial distortion coefficients of the lens.
- *r* <sup>2</sup> = *x* <sup>2</sup> + *y* <sup>2</sup>

Typically, two coefficients are sufficient for calibration. For severe distortion, such as in wide-angle lenses, you can select three coefficients to include *k* <sub>3</sub>.

#### Tangential Distortion

Tangential distortion occurs when the lens and the image plane are not parallel. The tangential distortion coefficients model this type of distortion.

![Comparison of zero tangential distortion and tangential distortion](https://www.mathworks.com/help/vision/ug/calibration_tangential_distortion.png)

The distorted points are denoted as (*x* <sub>distorted</sub>, *y* <sub>distorted</sub>):

*x* <sub>distorted</sub> = *x* + \[2 \* *p* <sub>1</sub> \* *x* \* *y* + *p* <sub>2</sub> \* (*r* <sup>2</sup> + 2 \* *x* <sup>2</sup>)\]

*y* <sub>distorted</sub> = *y* + \[*p* <sub>1</sub> \* (*r* <sup>2</sup> + 2 \* *y* <sup>2</sup>) + 2 \* *p* <sub>2</sub> \* *x* \* *y*\]

- *x*, *y* — Undistorted pixel locations. *x* and *y* are in normalized image coordinates. Normalized image coordinates are calculated from pixel coordinates by translating to the optical center and dividing by the focal length in pixels. Thus, *x* and *y* are dimensionless.
- *p* <sub>1</sub> and *p* <sub>2</sub> — Tangential distortion coefficients of the lens.
- *r* <sup>2</sup> = *x* <sup>2</sup> + *y* <sup>2</sup>

## See Also

### Apps

- [Camera Calibrator](https://www.mathworks.com/help/vision/ref/cameracalibrator-app.html) | [Stereo Camera Calibrator](https://www.mathworks.com/help/vision/ref/stereocameracalibrator-app.html)

### Topics

- [Implement Visual SLAM in MATLAB](https://www.mathworks.com/help/vision/ug/visual-simultaneous-localization-and-mapping-slam-overview.html)
- [Using the Single Camera Calibrator App](https://www.mathworks.com/help/vision/ug/using-the-single-camera-calibrator-app.html)
- [Using the Stereo Camera Calibrator App](https://www.mathworks.com/help/vision/ug/using-the-stereo-camera-calibrator-app.html)
- [Evaluating the Accuracy of Single Camera Calibration](https://www.mathworks.com/help/vision/ug/evaluating-the-accuracy-of-single-camera-calibration.html)
- [Fisheye Calibration Basics](https://www.mathworks.com/help/vision/ug/fisheye-calibration-basics.html)
- [Configure Monocular Fisheye Camera](https://www.mathworks.com/help/driving/ug/configure-monocular-fisheye-camera.html) (Automated Driving Toolbox)
- [Calibrate a Monocular Camera](https://www.mathworks.com/help/driving/ug/calibrate-a-monocular-camera.html) (Automated Driving Toolbox)
- [Measuring Planar Objects with a Calibrated Camera](https://www.mathworks.com/help/vision/ug/measuring-planar-objects-with-a-calibrated-camera.html)
- [Structure from Motion from Two Views](https://www.mathworks.com/help/vision/ug/structure-from-motion-from-two-views.html)
- [Structure from Motion from Multiple Views](https://www.mathworks.com/help/vision/ug/structure-from-motion-from-multiple-views.html)

[^1]: \[1\] Zhang, Z. “A Flexible New Technique for Camera Calibration.” *IEEE Transactions on Pattern Analysis and Machine Intelligence*. Vol. 22, No. 11, 2000, pp. 1330–1334.

[^2]: \[2\] Heikkila, J., and O. Silven. “A Four-step Camera Calibration Procedure with Implicit Image Correction.” *IEEE International Conference on Computer Vision and Pattern Recognition*.1997.

[^3]: \[3\] Bouguet, J. Y. “Camera Calibration Toolbox for Matlab.” Computational Vision at the California Institute of Technology.