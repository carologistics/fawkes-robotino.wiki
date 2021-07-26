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

### Retrain YOLO
Darknet provides a training function that can be called in terminal by `./darknet detector train data/obj.data yolo-obj.cfg backup\new-yolo-weights.weights`. To set it up:

1. prepare the data set
    * take images of target objects
    * label them with e.g. [labelImg](https://github.com/tzutalin/labelImg)
    * use augmentation on training set: [cropping and padding](https://imgaug.readthedocs.io/en/latest/source/overview/size.html#cropandpad),
[rotation in multiples of 90°](https://imgaug.readthedocs.io/en/latest/source/overview/geometric.html#rot90),
[cutout](https://imgaug.readthedocs.io/en/latest/source/overview/arithmetic.html#cutout),
[dropout](https://imgaug.readthedocs.io/en/latest/source/overview/arithmetic.html#dropout)
    * NOTE: YOLOv4 has integrated augmentation already (most of which can be seen [here](https://github.com/AlexeyAB/darknet/wiki/CFG-Parameters-in-the-%5Bnet%5D-section))

2. modify amount of classes and filters at 3 locations in [yolo-obj.conf](https://github.com/carologistics/fawkes-robotino/blob/common/current/cfg/yolo/yolo-obj.cfg) and in [obj.names](https://github.com/carologistics/fawkes-robotino/blob/common/current/cfg/yolo/obj.names) as explained in [this guide](https://github.com/AlexeyAB/darknet#how-to-train-to-detect-your-custom-objects)
3. write obj.data and train.txt as explained in [this guide](https://github.com/AlexeyAB/darknet#how-to-train-to-detect-your-custom-objects)
4. start training
5. end up with new weights in backup\new-yolo-weights.weights