# tms_ur_listenerの立ち上げ(192.168.4.120~125)
```sh
ssh pi@192.168.4.120
roslaunch tms_ur_listener tms_ur_listener_client.launch
```
↑これを120~125の6台分行う。

# tms_ur_speakerの立ち上げ(192.168.4.129)
```sh
ssh pi@192.168.4.129
rosrun tms_ur_speaker tms_ur_speaker_node
```

# 楽にSSHする方法
B-Senサーバー上で、terminatorを立ち上げ「piterm」コマンドで7台一気にSSHできる<br>
120|121<br>
122|123<br>
124|125<br>
129|xxx<br>