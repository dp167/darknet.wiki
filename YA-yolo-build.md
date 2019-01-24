Using darknet to create a program that builds on YOLOv3 

**Phase 1: Get YOLO running**

[] cloned the repository from darknet and followed the wiki here 

https://github.com/pjreddie/darknet/wiki/YOLO:-Real-Time-Object-Detection] 

[]ran in to issue when attempting to run in terminal 

       ---- was running the wrong command prompt found in the original darknet by @pjreddie

       ./darknet yolo test cfg/yolo.cfg <path>/yolo.weights <image>
      
      this prompt is outdated and belongs to the orignal yolo. I am running YOLOv3 

[] found solution through @AlexyAB

----- ./darknet detector test cfg/combine9k.data cfg/yolo9000.cfg yolo9000.weights data/dog.jpg

^^^^^^^ this command prompt plus adding yolo9000.weights to my directory 

[] now it works with the pre-trained yolo9000 data set 

**Phase 2: Running YOLO with video footage**






