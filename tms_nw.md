## 1. Installation
### Install NodeJS 最新版のNodeJSをインストール
1. `sudo apt install -y nodejs npm` 

    nodejs, npmをインストール
1. `sudo npm install n -g`　

    n packageをインストール
1. `sudo n stable`　

    n packageを使ってnodeをインストール
1. `sudo apt purge -y nodejs npm`　

    古いほうのnodejs, npm をアンインストール
1. `exec $SHELL -l` 

    再ログイン
1. `node -v` 

    バージョン確認

1. `roscd tms_nw_svr` 
1. `npm i`　

    必要なモジュールをインストール
1. `roscd tms_nw_rp`
1. `npm i`　

    必要なモジュールをインストール
1. `cm`

## 2. Commands
### 2.1 tms_nw_svr
1. `roscd tms_nw_svr`
1. `node server`

### 2.2 tms_nw_api
1. `rosrun tms_nw_api`

### 2.3 tms_nw_rp
1. `roscd tms_nw_rp`
1. `node server`