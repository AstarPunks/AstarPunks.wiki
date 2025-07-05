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

# minatoノードの構築

 * 依存パッケージのインストール

```
root@minato:~# sudo apt install -y build-essential curl wget git clang pkg-config libssl-dev \
  libclang-dev llvm lz4 unzip make cmake
```

 * rustのインストール

```
curl https://sh.rustup.rs -sSf | sh
source $HOME/.cargo/env
rustup update nightly
rustup target add wasm32-unknown-unknown --toolchain nightly
```

 * GitHubからノードのソースを取得
bash
コピーする
編集する


# 参考文献

 * https://docs.soneium.org/docs/builders/node
 * https://note.com/tksarahweb3/n/n97bfc88271b7





