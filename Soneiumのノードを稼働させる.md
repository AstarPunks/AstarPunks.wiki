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

# ノード実行用のディレクトリの作成

```
root@minato:~# mkdir soneium-minato-node
root@minato:~# cd soneium-minato-node
root@minato:~/soneium-minato-node#
```

 *  docker-compose.ymlおよびsample.envファイルをフォルダーにコピーします。

```
root@minato:~/soneium-minato-node# cat > docker-compose.yml
version: '3.8'

services:
  op-geth-minato:
    image: us-docker.pkg.dev/oplabs-tools-artifacts/images/op-geth:v1.101503.2
    entrypoint: >
      geth --datadir=/data/optimism --http --http.corsdomain=* --http.vhosts=*
      --http.addr=0.0.0.0 --http.api=web3,debug,eth,txpool,net,engine --ws
      --ws.addr=0.0.0.0 --ws.port=8546 --ws.origins=* --ws.api=debug,eth,txpool,net,engine
      --syncmode=full --gcmode=archive --maxpeers=100 --authrpc.vhosts=*
      --authrpc.addr=0.0.0.0 --authrpc.port=8551 --authrpc.jwtsecret=/etc/optimism/jwt.txt --metrics
      --metrics.addr=0.0.0.0 --metrics.expensive --metrics.port=6060
      --rollup.disabletxpoolgossip=false --rpc.allow-unprotected-txs=true --db.engine=pebble --state.scheme=hash
      --port=30303
      --bootnodes=enode://3b374fde1c0c766f521b54dbbbe7f9eabf906392e1bc4d7e7935e59f48a10852ba9ac301a0aab7de39ed219338e62ac904749a1fb26e48565836793cfe070d8a@35.72.109.28:30303,enode://17282ca4df935246fff38dc2309f028c646c68e32f957e1a381682912d94e87c14260b1c19ce42708fd2b71fbb115fce03399433dd8af5faf5420eb1b07baa34@54.92.122.135:30303,enode://4c88742e5804ffe17eeee38e54a2e2a1f095639ac7b334bf3e9b772b730505d6c3ae34d41ae208805b6fe5b76755c9007896656bdf1e06c66a11dc69adbb3a30@52.193.252.228:30303
      --op-network=soneium-minato-sepolia
    ports:
      - "8551:8551"
      - "6060:6060"
      - "8545:8545"
      - "8546:8546"
      - "30303:30303"
    volumes:
      - op-geth-storage:/data/optimism
      - ./jwt.txt:/etc/optimism/jwt.txt
      - op-secrets:/etc/minato/secrets
    networks:
      - minato

  op-node-minato:
    image: us-docker.pkg.dev/oplabs-tools-artifacts/images/op-node:v1.13.0
    environment:
      - L1_URL
      - L2_URL
      - RPC_ADDR
      - RPC_PORT
      - L2_JWT_SECRET
      - L1_TRUST_RPC
      - L1_BEACON
      - SYNC_MODE
      - L1_RPC_KIND
      - OP_NODE_STATIC_PEERS
      - P2P_PRIV_PATH
      - P2P_DISCOVERY_PATH
      - P2P_PEERSTORE_PATH
      - P2P_ADVERTISE_IP
      - OP_NODE_P2P_PEER_BANNING
      - METRICS_ENABLED
      - METRICS_PORT
    command: >
      op-node --l1=${L1_URL} --l2=${L2_URL} --rpc.addr=${RPC_ADDR} --rpc.port=${RPC_PORT}
      --l2.jwt-secret=${L2_JWT_SECRET} --l1.trustrpc=${L1_TRUST_RPC} --l1.beacon=${L1_BEACON}
      --syncmode=${SYNC_MODE} --l1.rpckind=${L1_RPC_KIND} --p2p.static=${OP_NODE_STATIC_PEERS}
      --p2p.priv.path=${P2P_PRIV_PATH} --p2p.discovery.path=${P2P_DISCOVERY_PATH}
      --p2p.peerstore.path=${P2P_PEERSTORE_PATH} --metrics.enabled=${METRICS_ENABLED}
      --p2p.ban.peers=${OP_NODE_P2P_PEER_BANNING}
      --p2p.bootnodes=enr:-J24QF115OWADQGBt9G4hUTTYiBxZgYNzzzRpB2npFOmNk6IN89NkYIflCBr9hlbJbn2ClLMgAv-8dLJ8l9hn11hOMqGAZawx9oFgmlkgnY0gmlwhCNIbRyHb3BzdGFja4OaDwCJc2VjcDI1NmsxoQIm5ef5q7HLiFm2yu6fsWsCvxF99555NNZm2EvAcP8cJ4N0Y3CCJAaDdWRwgiQH,enr:-J24QIgqtFPdNjPRjcHr_J_puVeY_OVFXAUBTGcKWZeBGEFoY2KFLK2eT0a8NhWZROrl-rDwN2Fx0X6WAaqcmNLu8cyGAZaRwqxWgmlkgnY0gmlwhDZceoeHb3BzdGFja4OaDwCJc2VjcDI1NmsxoQI17LgPPkjI3_ASk_JvdUNbgpg8uUv4y4HV8uErOvwAEoN0Y3CCJAaDdWRwgiQH,enr:-J24QFea5V1F2sp1vXGsLYyyGgq10OK5E2n8pErQJtu0qU4AIQQRiOcnwKKDoauahQgXmZhpZafSr-jIDc1OxbWhQwuGAZbzWFAVgmlkgnY0gmlwhDTB_OSHb3BzdGFja4OaDwCJc2VjcDI1NmsxoQNXOdzEtjWW7gMBpImPoDh1o15_cn4ufgpUmh_teSz4NIN0Y3CCJAaDdWRwgiQH
      --metrics.port=${METRICS_PORT}
      --network=soneium-minato-sepolia
    ports:
      - "9545:9545"
      - "7310:7310"
      - "9222:9222"
    volumes:
      - op-node-storage:/data/optimism
      - ./jwt.txt:/etc/optimism/jwt.txt
      - op-secrets:/etc/minato/secrets
    networks:
      - minato

volumes:
  op-geth-storage:
  op-node-storage:
  op-secrets:

networks:
  minato:
    driver: bridge

^C
```

```
root@minato:~/soneium-minato-node# cat > sample.env
L1_URL=https://sepolia-l1.url
L1_BEACON=https://sepolia-beacon-l1.url
L2_URL=http://op-geth-minato:8551
RPC_ADDR=127.0.0.1
RPC_PORT=9545
L2_JWT_SECRET=/etc/optimism/jwt.txt
L1_TRUST_RPC=true
SYNC_MODE=execution-layer
L1_RPC_KIND=standard
OP_NODE_STATIC_PEERS=/dns4/peering-01.prd.hypersonicl2.com/tcp/9222/p2p/16Uiu2HAm36ufaFmS3tjSjkUnwSJmQN8W8fZ8yXiu2AYL2o11EgcK,/dns4/peering-02.prd.hypersonicl2.com/tcp/9222/p2p/16Uiu2HAmPkRbG8kkhJ3JWmrqeiMvy1hWXFSz4s4rncVe8YiCJHmx
P2P_PRIV_PATH=/data/optimism/p2p.key
P2P_DISCOVERY_PATH=/data/optimism/p2p.db
P2P_PEERSTORE_PATH=/data/optimism/p2p-peerstore.db
P2P_ADVERTISE_IP=<Node Public IP>
OP_NODE_P2P_PEER_BANNING=false
METRICS_ENABLED=true
METRICS_PORT=7310
^C
```

# JWTシークレットを生成する

```
root@minato:~/soneium-minato-node# openssl rand -hex 32 > jwt.txt
```

# 環境変数を設定する

```
root@minato:~/soneium-minato-node# mv sample.env .env
```

# 環境変数を環境に合わせて書き換える

```
root@minato:~/soneium-minato-node# diff -ur sample.env .env
--- sample.env  2025-07-05 10:21:35.975461331 +0000
+++ .env        2025-07-05 10:07:11.658570234 +0000
@@ -1,5 +1,5 @@
-L1_URL=https://sepolia-l1.url
-L1_BEACON=https://sepolia-beacon-l1.url
+L1_URL=https://ethereum-sepolia-rpc.publicnode.com
+L1_BEACON=https://sepolia.beaconstate.info
 L2_URL=http://op-geth-minato:8551
 RPC_ADDR=127.0.0.1
 RPC_PORT=9545
@@ -11,7 +11,7 @@
 P2P_PRIV_PATH=/data/optimism/p2p.key
 P2P_DISCOVERY_PATH=/data/optimism/p2p.db
 P2P_PEERSTORE_PATH=/data/optimism/p2p-peerstore.db
-P2P_ADVERTISE_IP=<Node Public IP>
+P2P_ADVERTISE_IP=18.183.134.33
 OP_NODE_P2P_PEER_BANNING=false
 METRICS_ENABLED=true
 METRICS_PORT=7310
```

# minatoノードを起動する

```
root@minato:~/soneium-minato-node# docker compose up -d
WARN[0000] /root/soneium-minato-node/docker-compose.yml: the attribute `version` is obsolete, it will be ignored, please remove it to avoid potential confusion
[+] Running 7/7
 ✔ op-geth-minato Pulled                                                                                          16.3s
   ✔ f18232174bc9 Pull complete                                                                                    2.0s
   ✔ 50f5fdc1c8b7 Pull complete                                                                                    2.5s
   ✔ 1f4b454dccef Pull complete                                                                                   11.8s
 ✔ op-node-minato Pulled                                                                                          18.7s
   ✔ 0a9a5dfd008f Pull complete                                                                                    4.6s
   ✔ 717620212625 Pull complete                                                                                   14.2s
[+] Running 6/6
 ✔ Network soneium-minato-node_minato              Created                                                         0.0s
 ✔ Volume "soneium-minato-node_op-node-storage"    Created                                                         0.0s
 ✔ Volume "soneium-minato-node_op-secrets"         Created                                                         0.0s
 ✔ Volume "soneium-minato-node_op-geth-storage"    Created                                                         0.0s
 ✔ Container soneium-minato-node-op-node-minato-1  Started                                                         0.6s
 ✔ Container soneium-minato-node-op-geth-minato-1  Started                                                         0.7s
```

# minatoノードのログを確認する

```
root@minato:~/soneium-minato-node# docker compose logs -f op-geth-minato
WARN[0000] /root/soneium-minato-node/docker-compose.yml: the attribute `version` is obsolete, it will be ignored, please remove it to avoid potential confusion
op-geth-minato-1  | INFO [07-05|10:07:20.470] Starting geth on an OP network...        network=soneium-minato-sepolia
op-geth-minato-1  | INFO [07-05|10:07:20.470] Bumping default cache on mainnet         provided=1024 updated=4096
op-geth-minato-1  | INFO [07-05|10:07:20.471] Maximum peer count                       ETH=100 total=100
op-geth-minato-1  | INFO [07-05|10:07:20.473] Smartcard socket not found, disabling    err="stat /run/pcscd/pcscd.comm: no such file or directory"
(snip)
op-geth-minato-1  | INFO [07-05|10:07:21.129] Chain ID:  1946 (soneium-minato)
op-geth-minato-1  | INFO [07-05|10:07:21.129] Consensus: Optimism
```

# ドキュメントの指示に従って docker compose up を実行すると、2 つのノードが起動します。

```
root@minato:~/soneium-minato-node# docker ps
CONTAINER ID   IMAGE                                                                 COMMAND                  CREATED          STATUS          PORTS                                                                                                                                                                                                                   NAMES
5107dd8f15e1   us-docker.pkg.dev/oplabs-tools-artifacts/images/op-geth:v1.101503.2   "geth --datadir=/dat…"   38 minutes ago   Up 38 minutes   0.0.0.0:6060->6060/tcp, [::]:6060->6060/tcp, 0.0.0.0:8545-8546->8545-8546/tcp, [::]:8545-8546->8545-8546/tcp, 0.0.0.0:8551->8551/tcp, [::]:8551->8551/tcp, 0.0.0.0:30303->30303/tcp, [::]:30303->30303/tcp, 30303/udp   soneium-minato-node-op-geth-minato-1
d387b20cc8dd   us-docker.pkg.dev/oplabs-tools-artifacts/images/op-node:v1.13.0       "op-node --l1=https:…"   38 minutes ago   Up 38 minutes   0.0.0.0:7310->7310/tcp, [::]:7310->7310/tcp, 0.0.0.0:9222->9222/tcp, [::]:9222->9222/tcp, 0.0.0.0:9545->9545/tcp, [::]:9545->9545/tcp                                                                                   soneium-minato-node-op-node-minato-1
```

#  op-geth-minato（実行クライアント）

 * Soneium L2チェーンの「Ethereum実装部分」
 * スマートコントラクトの実行やトランザクション処理を担当
 * JSON-RPC（例：localhost:8545）の受け口でもある
 * ローカル状態を保持して実際に EVM を動かしている
 * ログの確認方法

```
docker compose logs -f op-node-minato
```

#  op-node-minato（ロールアップノード）

 * L2ネットワークにおける状態管理とL1（Sepolia）との同期処理を担う
 * L1ブロックから新しいL2ブロックを構築したり検証したりする
 * 他のノードとピアリングして L2 の一貫性を保つ
 * op-geth に対して、状態遷移を指示する役割もある
 * ログの確認方法

```
docker compose logs -f op-geth-minato    
```

# デフォルト初期起動時のリッスンポート一覧

```
root@minato:~/soneium-minato-node# netstat -lnp
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name
tcp        0      0 127.0.0.53:53           0.0.0.0:*               LISTEN      3707/systemd-resolv
tcp        0      0 0.0.0.0:30303           0.0.0.0:*               LISTEN      14986/docker-proxy
tcp        0      0 0.0.0.0:8551            0.0.0.0:*               LISTEN      14970/docker-proxy
tcp        0      0 0.0.0.0:8545            0.0.0.0:*               LISTEN      14941/docker-proxy
tcp        0      0 0.0.0.0:8546            0.0.0.0:*               LISTEN      14955/docker-proxy
tcp        0      0 0.0.0.0:9545            0.0.0.0:*               LISTEN      15071/docker-proxy
tcp        0      0 0.0.0.0:9222            0.0.0.0:*               LISTEN      15053/docker-proxy
tcp        0      0 0.0.0.0:7310            0.0.0.0:*               LISTEN      15035/docker-proxy
tcp        0      0 127.0.0.54:53           0.0.0.0:*               LISTEN      3707/systemd-resolv
tcp        0      0 0.0.0.0:6060            0.0.0.0:*               LISTEN      14926/docker-proxy
tcp        0      0 0.0.0.0:5355            0.0.0.0:*               LISTEN      3707/systemd-resolv
tcp        0      0 0.0.0.0:22              0.0.0.0:*               LISTEN      7700/sshd: /usr/sbi
tcp6       0      0 :::30303                :::*                    LISTEN      14994/docker-proxy
tcp6       0      0 :::8551                 :::*                    LISTEN      14978/docker-proxy
tcp6       0      0 :::8545                 :::*                    LISTEN      14947/docker-proxy
tcp6       0      0 :::8546                 :::*                    LISTEN      14962/docker-proxy
tcp6       0      0 :::9545                 :::*                    LISTEN      15078/docker-proxy
tcp6       0      0 :::9222                 :::*                    LISTEN      15062/docker-proxy
tcp6       0      0 :::7310                 :::*                    LISTEN      15043/docker-proxy
tcp6       0      0 :::6060                 :::*                    LISTEN      14933/docker-proxy
tcp6       0      0 :::5355                 :::*                    LISTEN      3707/systemd-resolv
tcp6       0      0 :::22                   :::*                    LISTEN      7700/sshd: /usr/sbi
udp        0      0 0.0.0.0:5355            0.0.0.0:*                           3707/systemd-resolv
udp        0      0 127.0.0.54:53           0.0.0.0:*                           3707/systemd-resolv
udp        0      0 127.0.0.53:53           0.0.0.0:*                           3707/systemd-resolv
udp        0      0 172.31.44.158:68        0.0.0.0:*                           2422/systemd-networ
udp6       0      0 :::5355                 :::*                                3707/systemd-resolv
```




# 参考文献

 * https://docs.soneium.org/docs/builders/node
 * https://note.com/tksarahweb3/n/n97bfc88271b7





