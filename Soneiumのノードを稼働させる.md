# Soneiumのノードを稼働させる

# AWSでインスタンスを構築する

![image](https://github.com/user-attachments/assets/050dfbc8-17ce-44e3-aa21-4d483199b949)

# SSH接続の確認

```
$ ssh -i minato.pem admin@15.168.166.10
Linux ip-172-31-18-41 6.1.0-32-cloud-amd64 #1 SMP PREEMPT_DYNAMIC Debian 6.1.129-1 (2025-03-06) x86_64

The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.
admin@ip-172-31-18-41:~$
````

# dockerの構築

```
# 1. パッケージ情報を更新
sudo apt-get update

# 2. 必要なパッケージをインストール
sudo apt-get install -y ca-certificates curl gnupg

# 3. Docker GPGキー用ディレクトリを作成
sudo install -m 0755 -d /etc/apt/keyrings

# 4. DockerのGPGキーを取得
curl -fsSL https://download.docker.com/linux/debian/gpg | sudo tee /etc/apt/keyrings/docker.asc > /dev/null

# 5. GPGキーに適切なパーミッションを付与
sudo chmod a+r /etc/apt/keyrings/docker.asc

# 6. Dockerリポジトリを追加（UbuntuではなくDebianに修正）
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# 7. パッケージ情報を更新
sudo apt-get update

# 8. Docker関連パッケージをインストール
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

# docker composeのインストール

```
$ sudo apt-get install docker-compose-plugin
$ docker compose version
Docker Compose version v2.38.1
```




# 参考文献

 * https://docs.soneium.org/docs/builders/node
 * https://note.com/tksarahweb3/n/n97bfc88271b7





