# How to Use Global IP Address in ROS
### 使用するホスト名とIPアドレスの確認(例)
| ホスト名 | ローカルIP | グローバルIP |
| :---: | :---: | :---: |
| CFSZ6-4L | 192.168.102.2 | 10.52.18.2 |
| NUC8i5BEK (roscore) | 192.168.103.2 | 10.52.18.3 |
| P2SEN-1 | 192.168.104.2 | 10.52.18.4 |
| P2SEN-2 | 192.168.105.2 | 10.52.18.5 |
| P2SEN-3 | 192.168.106.2 | 10.52.18.6 |
| P2SEN-4 | 192.168.107.2 | 10.52.18.7 |

## ルータ側
* NAT(ないしポートマッピング)の設定

以下のように設定し、ローカルIPとグローバルIPを対応させてください
![PortMapping](https://user-images.githubusercontent.com/19280041/69898590-cc34e300-139e-11ea-964f-75d43330a747.png)
この段階でsshやnetcatなどを使って、きちんと設定できているか確認しておくと良いです

(加えて、パケットフィルタの設定も必要かもしれません)

## PC側

* `/etc/hosts`の編集

これにより、ホスト名とIPアドレスを対応させます <br>
例えば、CFSZ6-4Lでは以下のように追記します
```
127.0.0.1 localhost
#127.0.1.1 CFSZ6-4L

# ROS LTE
## Me (Local IP)
192.168.102.2 CFSZ6-4L
## Others (Global IP)
10.52.18.3 NUC8i5BEK
10.52.18.4 P2SEN-1
10.52.18.5 P2SEN-2
10.52.18.6 P2SEN-3
10.52.18.7 P2SEN-4
```
自分のホスト名に対してはローカルIPを、他のホスト名に対してはグローバルIPを対応させます

* `~/.bashrc`の編集

&diams; roscoreを立ち上げるマシン(NUC8i5BEK)では、自分のローカルIPを設定します
```
export ROS_MASTER_URI=http://192.168.103.2:11311
```

&diams; それ以外のマシンでは、roscoreを立ち上げるマシンのグローバルIPを設定します
```
export ROS_MASTER_URI=http://10.52.18.3:11311
```

`~/.bashrc`にはROS_MASTER_URIのみ設定し、ROS_HOSTNAMEやROS_IPは設定しないでください