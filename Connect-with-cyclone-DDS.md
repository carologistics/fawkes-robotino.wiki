Add to your bashrc:
```
export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp
export CYCLONEDDS_URI=file:///$HOME/cyclone_dds.xml
```

And create in your home directory the `cyclone_dds.xml`
```
<?xml version="1.0" encoding="UTF-8" ?>
<CycloneDDS xmlns="https://cdds.io/config" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="https://cdds.io/config https://raw.githubusercontent.com/eclipse-cyclonedds/cyclonedds/master/etc/cyclonedds.xsd">
  <Domain Id="${ROS_DOMAIN_ID}">
   <Discovery>
   <Peers>
   <Peer Address="localhost"/>
   <Peer Address="rb1"/>
   <Peer Address="rb2"/>
   <Peer Address="rb3"/>
   </Peers>
    <ParticipantIndex>auto</ParticipantIndex>
    <MaxAutoParticipantIndex>100</MaxAutoParticipantIndex>
   </Discovery>
    <General>
      <Interfaces>
        <NetworkInterface name="<NEWORK INTERFACE FROM YOU!!!!>"/>
      </Interfaces>
      <AllowMulticast>false</AllowMulticast>
      <EnableMulticastLoopback>true</EnableMulticastLoopback>
    </General>
  </Domain>
</CycloneDDS>
```

YOU NEED TO SET THE NETWORK INTERFACE IN THIS CONFIG!!

Add your IP as a peer to the file of the robotino at: 
```
vim /home/robotino/nav2_ws/src/ros2-navigation/nav2_bringup/cyclone_dds/cyclone_dds.xml
```


# Remove it after you are done!!!