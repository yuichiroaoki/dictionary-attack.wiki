## Wifiの接続手順
### 1. Wifiカードを取得
```
iwconfig  
```
### 2. Wifiをスキャンし、接続可能なネットワークの名前を取得
```
sudo iwlist wlo1 scan | grep ESSID
```

### 3. Wifiに接続
```
nmcli d wifi connect NAME password PASSWORD
```

## パスワードが違った際のポップアップ
動作環境： ubuntu20.04
上記のコマンドでパスワードが違った際には以下のようなポップアップが表示される

![image](https://user-images.githubusercontent.com/45054071/166619404-d35179ed-dca7-4d57-a4a9-8fadd5c4b228.png)

参考
https://askubuntu.com/questions/1148947/prevent-supress-showing-popup-of-wifi-connection-asking-for-password-on-terminal
