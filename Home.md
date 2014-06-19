##  Multi-Camera Parallel Tracking and Mapping (MCPTAM)

MCPTAM is a set of [ROS](http://www.ros.org) nodes for running **Real-time 3D Visual Simultaneous Localization and Mapping (SLAM) using Multi-Camera Clusters**. It includes tools for calibrating both the intrinsic and extrinsic parameters of the individual cameras within the rigid camera rig.

MCPTAM is released under the "GNU General Public License, version 3":http://creativecommons.org/licenses/GPL/3.0/.

&nbsp;

h2. Download

h3. Latest Stable Release

* 0.1.1 (2014-04-10)
 
 * "mcptam-0.1.1.tar.gz":/redmine/attachments/download/22 @(md5: 335bcbeff5e5a788147f2243d8163aef)@ 
 * "mcptam-0.1.1.zip":/redmine/attachments/download/23 @(md5: 67965454197fe30e07dd149825d6567f)@

Source can be exported from the SVN repository using:
<pre>
$ svn export https://ncfrn.mcgill.ca:8181/scm/svn/mcptam/tags/REL-0.1.1 mcptam
</pre>

h3. Previous Stable Releases

* 0.1.0 (2014-04-02)
 
 * "mcptam-0.1.0.tar.gz":/redmine/attachments/download/24 @(md5: 5a6e893a1827077aaf11a81eea2b631e)@ 
 * "mcptam-0.1.0.zip":/redmine/attachments/download/25 @(md5: 6b99a1982442edf5f423069d46f4dbba)@

Source can be exported from the SVN repository using:
<pre>
$ svn export https://ncfrn.mcgill.ca:8181/scm/svn/mcptam/tags/REL-0.1.0 mcptam
</pre>

h3. Latest Development Source Code

Can be checked out of the SVN repository at https://ncfrn.mcgill.ca:8181/scm/svn/mcptam/

&nbsp;

h2. Getting-Started Guide

To get started, visit the [[Quick-Start Guide]].

It is possible to run MCPTAM in a Client-Server configuration where the client tracks the real-time pose of the cluster with respect to the map which is generated on the server. See this [[ClientServerGuide|Client/Server Guide]].

&nbsp;

h2. Overview

MCPTAM is an extension of the "Parallel Tracking and Mapping [PTAM]":http://www.robots.ox.ac.uk/~gk/PTAM/ software from "Isis Innovation Limited":http://www.isis-innovation.com/. It is a collaborative project within the "NSERC Canadian Field Robotics Network [NCFRN]":http://ncfrn.cim.mcgill.ca/.

The MCPTAM system is a modified version of the PTAM software for use with multiple heterogeneous wide-angle field-of-view (FOV) lens central cameras rigidly connected together into a cluster. The software solves the 3D Simultaneous Localization and Mapping (SLAM) problem in real-time using only the images from the set of component cameras through a relative motion trajectory. The algorithm has been completely integrated into the "Robot Operating System [ROS]":http://www.ros.org development environment.

The camera model of PTAM is replaced by a "Taylor omnidirectional camera model":https://sites.google.com/site/scarabotix/ocamcalib-toolbox capable of representing devices with FOV greater than 180 degrees. To accommodate for the large radial distortions in these types of cameras, MCPTAM modifies the point feature patch-warping and matching process to search on the image-space epipolar arcs.

The PTAM Bundle Adjustment (BA) back-end has been completely replaced by an optimization algorithm using the flexible "g2o":http://openslam.org/g2o.html framework. The rigid cluster configuration for the component cameras is represented as a collection of Keyframes (KF) with known position and orientation with respect to a base Multi-Keyframe (MKF), which itself has a position and orientation in the world frame which must be estimated. In this parameterization, the KFs correspond to the individual camera coordinate frames and the MKFs correspond to the poses of the camera cluster through its motion trajectory within the unknown environment.

Unlike the PTAM algorithm, the MCPTAM system is capable of recovering the correct global scale of the motion and structure by taking advantage of FOV overlap if it exists between the component cameras. When a point feature is observed in two cameras at the same point in time, the depth of that feature can be accurately triangulated using the known calibration between the cameras. Along these lines, the image-based map initialization phase of PTAM is replaced by constructing an initial map of point features observed and triangulated within the intersection of the overlapping FOV of the cluster cameras at the first time step. 

If there is not sufficient FOV overlap to fully initialize the system in this way, MCPTAM is still able to resolve the full SLAM solution. The known extrinsic calibration between the cameras, along with the relative motion of the camera cluster and target environment, allow for the full motion and structure recovery despite no overlap in the camera FOVs. This allows for the cameras to be arranged to cover as wide a collective FOV as possible and provide well-constrained localization estimates. It also maximizes the chances of observing stable trackable feature points in the environment to prevent the system from becoming lost.

&nbsp;

h2. Authors

*Adam Harmat* from the "Aerospace Mechatronics Lab [AML]":http://robotairshipfacility.mcgill.ca at "McGill University":http://www.mcgill.ca
"LinkedIn Profile":http://www.linkedin.com/in/adamharmat

*Michael Tribou* from the "Waterloo Autonomous Vehicle Laboratory [WAVELab]":http://wavelab.uwaterloo.ca at the "University of Waterloo":http://www.uwaterloo.ca
"LinkedIn Profile":http://www.linkedin.com/in/michaeltribou
"WAVELab Profile":http://wavelab.uwaterloo.ca/?q=node/187
"Multicamera Cluster SLAM Research":http://wavelab.uwaterloo.ca/?q=multicamera
"YouTube Channel":http://www.youtube.com/michaeltribou

&nbsp;

h2. Related Publications

[1] A Harmat, I Sharf, and M Trentini. Parallel tracking and mapping with multiple cameras on an unmanned aerial vehicle. In _Proceedings of the International Conference on Intelligent Robotics and Applications_, volume 1, pages 421-432, 2012. ("pdf":http://link.springer.com/chapter/10.1007/978-3-642-33509-9_42) ([[bib_harmat_2012_ptammcuav|bib]]).

[2] M J Tribou. _Relative pose estimation using non-overlapping multicamera clusters_. PhD thesis, University of Waterloo, 2014. ("pdf":http://hdl.handle.net/10012/8141) ([[bib_tribou_2014_rpeunmc|bib]])

&nbsp;

h2. Videos

"Videos of MCPTAM running on video streams from a Quadrotor UAV":http://www.youtube.com/playlist?list=PLTiOdWPWjN1wpDWDnFCpcifjB-F3u8gn7

&nbsp;

h2. License

Multi-Camera Parallel Tracking and Mapping (MCPTAM) is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version.

This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the GNU General Public License for more details.

You should have received a copy of the GNU General Public License along with this program.  If not, see http://www.gnu.org/licenses/.

