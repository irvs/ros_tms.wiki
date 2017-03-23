## Single tracker
## Prepare Portable(URG-04LX-UG01)

[[images/portable.png|width=100px]]

## Run urg_node
1.start runnning urg_node on each three portables
```
roslaunch tms_ss_pot pot_urg.launch 
```

## Run human_tracker_node 
1. start running human_trakcer_node 
2. before runnninng confirm three potables connect(if not laserpoints, not start) 
```
rosrun tms_ss_pot urg_tracker
```
## muliti tracker
## B-sen
1. ポータブルの電源を入れる
2. サーバPCはなるべく有線接続する（IP 192.168.4.26や192.168.4.170など）
3. ポータブルにssh接続する
```
ssh odroid@192.168.4.181 //キッチンの上
ssh odroid@192.168.4.184 //戸棚の上
ssh odroid@192.168.4.187 //inteligent棚
password: odroid
```
roscore //サーバPCにて(192.168.4.26や192.168.4.170など　ROS_MASTER確認)

4. sudo chmod a+rw /dev/ttyACM0　//それぞれのodroid上で
5. roslaunch tms_ss_pot pot_urg.launch //それぞれのodroid上で　LRF起動
6. rostopic echo /scan　//サーバPCにて
7. roslaunch tms_ss_pot tracker_multi_demo.launch //サーバPCにて全ノード立ち上げ




