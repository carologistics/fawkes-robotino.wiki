                                                                                
## 1. ROS2 Setup                                                                
                                                                                
- [Install](https://docs.ros.org/en/galactic/Installation/Fedora-Development-Setup.html) the needed dependencies
- Download ROS2, you can follow the first 2 (Get Ros2 code, rosdep) [instructions](https://docs.ros.org/en/galactic/Installation/Ubuntu-Development-Setup.html#galactic-linux-dev-get-ros2-code).
- The build command differs from the listed one:                                
`colcon build --symlink-install --cmake-args -DBUILD_TESTING=OFF`                                                  
- If you didn't installed ROS1 beforehand you have to ignore the ros1-bridge via:                                      
`touch src/ros2/ros1_bridge/COLCON_IGNORE`                                                                         
 expected stderr (can be ignored): `3 packages had stderr output: rviz_common rviz_default_plugins rviz_rendering`     
                                                                                
## 2. Setup ssh                                                                        
- Update /etc/hosts:                                                                                
`
172.26.108.81 robotino-base-1 rb1                                                                                     
172.26.108.82 robotino-base-2 rb2                                                                                      
172.26.108.83 robotino-base-3 rb3`                                                                                     

- Update ~/.ssh/config:                                                                                                     
`                                                                                                                      
Host rb1                                                                                                               
 User robotino                                                                 
Host rb2                                                                        
 User robotino                                                                 
Host rb3                                                                        
 User robotino                                                                 
`                                                                               
`ssh-copy-id rb3`                                                                 
-> Accessing the robots is now possible via `ssh rb(1-3)`                                

### Further notes:                                                                                
Starting screen (`sf`) will automaticly start/enter a screen session with 5 shells containing the needed shortcuts already setup to start/use the robotino                                             
e.g. `./fawkes m-base-full-ros2,m-skiller`                                      
                                                                                
                                                                                
## 3. Map/Localization                                                          
                                                                                
To interact with the robotino published messages, the Domain id has to be exported:
`export ROS_DOMAIN_ID=41`                                                       
Using rviz2 you should now be able to access the messages and visualize the map, laserlines etc. if setup correctly.
Frames (X should be exchanges with the wanted robotino nr):                     
- laserscan: `/robotinobaseX/fawkes_scans/Laser_urg_filtered_360`               
- Add TF                                                                        
- Map `/robotinobaseX/global_costmap/costmap`                                   
- Costmap `/robotinobaseX/global_costmap/map`                                   
- To be able to use the pose estimate: right click on pos estimate; tool properties; and change the topic to  `/robotinpobaseX/interaction`, also change goal-pose to `/robotinobaseX/goal_pose`
Common Issues:                                                                  
- The laserlines are tilting cosntantly while standing still: Restart the Imu by repluging it.                                                                            
