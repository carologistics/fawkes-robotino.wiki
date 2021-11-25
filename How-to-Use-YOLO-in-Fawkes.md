We are using YOLOv4 from the original [darknet implementation](https://github.com/AlexeyAB/darknet) through OpenCV.

### Components
* [yolo-obj_final.weights:](https://rwth-aachen.sciebo.de/s/aBFlZHzifu6TqM6) model parameters
* [yolo-obj.cfg:](https://github.com/carologistics/fawkes-robotino/blob/common/current/cfg/yolo/yolo-obj.cfg) defines model architecture and training parameters
* [obj.names:](https://github.com/carologistics/fawkes-robotino/blob/common/current/cfg/yolo/obj.names) list of detectable object classes
* [Config Values](https://github.com/carologistics/fawkes-robotino/blob/common/current/cfg/conf.d/yolo_opencv.yaml)

### Run YOLO

[Workpiece detection](https://github.com/carologistics/fawkes-robotino/blob/common/current/src/lua/skills/robotino/detect_object.lua) uses the [YOLO](https://github.com/carologistics/fawkes-robotino/tree/common/current/src/plugins/yolo_opencv) and [Realsense2](https://github.com/fawkesrobotics/fawkes/tree/common/current/src/plugins/realsense2) Plugins.

**Run YOLO on Robotino:**

1. connect via VNP
2. start roscore and fawkes (m-yolo)
3. run ./skillet
4. go in front of workpiece with e.g. mps_align{}
5. run yolo_shelf_pick{} or detect_workpiece{}

**Run YOLO on Saved Images:**

Darknet provides a training function that can be called in terminal by `./darknet detector test test_data.data yolo-obj.cfg yolo-obj_final.weights`. Files referenced by Darknet commands can either use a path
relative to your darknet directory or its absolute path and can be placed anywhere.

**Run YOLO for Markerless Detection Challenge:**

1. create folder with:
    * folder with images to evaluate (jpg)
    * network files: yolo.weights and yolo.cfg files
    * RCAP_mps_detection script

2. adjust the following in the script:
    * directory names
    * output_image_width/height depending on the evaluated images
    * network structure and weights: yolo.weights and yolo.cfg
    * (optional) wait_between_detections

3. start RCAP_mps_detection
    * a key press skips the between detections

### (Re-)Train YOLO
Darknet provides a training function that can be called in terminal by `./darknet detector train data/obj.data yolo-obj.cfg backup\new-yolo-weights.weights`. To set it up:

1. prepare the data set
    * take images of target objects
    * label them with e.g. [labelImg](https://github.com/tzutalin/labelImg)
        * if labelImg is used, try out the auto save and single class mode in view
    * use augmentation on training set: [cropping and padding](https://imgaug.readthedocs.io/en/latest/source/overview/size.html#cropandpad),
[rotation in multiples of 90°](https://imgaug.readthedocs.io/en/latest/source/overview/geometric.html#rot90),
[cutout](https://imgaug.readthedocs.io/en/latest/source/overview/arithmetic.html#cutout),
[dropout](https://imgaug.readthedocs.io/en/latest/source/overview/arithmetic.html#dropout)
    * NOTE: YOLOv4 has integrated augmentation already (most of which can be seen [here](https://github.com/AlexeyAB/darknet/wiki/CFG-Parameters-in-the-%5Bnet%5D-section))
    * RCAP example: this jupyter notebook was used to augment trainings data for RCAP's Markerless Detection Challange. To use is:
        1. put all labeled data (jpg + txt file in yolo format [class, x, y, width, height]) in a folder placed in the same directory as the notebook
        2. change the number images used for training (num_train_data) to a reasonable number, e.g.: between 50% and 80% of all labeled data
        3. (optional) change config values, e.g.: folder names and new_img_name
        4. run PREPARE DATA and AUGMENTATION until CREATE TXT FILES
        5. a test, train, and augmented folder can be found in your directory

2. set up darknet
    1. clone and build [darknet](https://github.com/AlexeyAB/darknet)
    2. prepare data, e.g. in one folder including:
        * yolo.cfg (which determines the network structure)
            * it needs to be adjusted when using a new one structure or after changing the number of target classes as explained in [this guide](https://github.com/AlexeyAB/darknet#how-to-train-to-detect-your-custom-objects)
            * RCAP example: yolov4.cfg
        * obj/ (a folder with all images and labels from the test and training (or augmented) set
        * train.txt and test.txt as explained in [this guide](https://github.com/AlexeyAB/darknet#how-to-train-to-detect-your-custom-objects)
            * RCAP example: adjust yolo_data_path in the jupyter notebook (depending on your darknet setup) and run CREATE TXT FILES
        * obj.data (depending on your files as explained in [this guide](https://github.com/AlexeyAB/darknet#how-to-train-to-detect-your-custom-objects))
        * obj.names (txt file with all target classes)
            * RCAP example: obj.names
    3. start training
        * RCAP example:
    4. end up with new weights in backup\new-yolo-weights.weights