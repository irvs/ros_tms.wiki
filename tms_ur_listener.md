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
B-Senサーバー上で、terminatorを立ち上げ「piterm」コマンドで7台一気にSSHできる
120|121
122|123
124|125
129|xxx