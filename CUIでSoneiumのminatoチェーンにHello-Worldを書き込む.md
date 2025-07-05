# Foundryのインストール

```
root@minato:~# curl -L https://foundry.paradigm.xyz | bash
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100   167  100   167    0     0   1515      0 --:--:-- --:--:-- --:--:--  1518
100  2196  100  2196    0     0   6376      0 --:--:-- --:--:-- --:--:--  6376
Installing foundryup...

Detected your preferred shell is bash and added foundryup to PATH.
Run 'source /root/.bashrc' or start a new terminal session to use foundryup.
Then, simply run 'foundryup' to install Foundry.
root@minato:~# exec $SHELL -l
root@minato:~# foundryup


.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx

 ╔═╗ ╔═╗ ╦ ╦ ╔╗╔ ╔╦╗ ╦═╗ ╦ ╦         Portable and modular toolkit
 ╠╣  ║ ║ ║ ║ ║║║  ║║ ╠╦╝ ╚╦╝    for Ethereum Application Development
 ╚   ╚═╝ ╚═╝ ╝╚╝ ═╩╝ ╩╚═  ╩                 written in Rust.

.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx

Repo       : https://github.com/foundry-rs/foundry
Book       : https://book.getfoundry.sh/
Chat       : https://t.me/foundry_rs/
Support    : https://t.me/foundry_support/
Contribute : https://github.com/foundry-rs/foundry/blob/master/CONTRIBUTING.md

.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx

foundryup: installing foundry (version stable, tag stable)
foundryup: downloading forge, cast, anvil, and chisel for stable version
################################################################################################################# 100.0%
forge
cast
anvil
chisel
foundryup: downloading manpages
################################################################################################################# 100.0%
foundryup: use - forge 1.2.3-stable (a813a2cee7 2025-06-08T15:42:40.147013149Z)
foundryup: use - cast 1.2.3-stable (a813a2cee7 2025-06-08T15:42:40.147013149Z)
foundryup: use - anvil 1.2.3-stable (a813a2cee7 2025-06-08T15:42:40.147013149Z)
foundryup: use - chisel 1.2.3-stable (a813a2cee7 2025-06-08T15:42:40.147013149Z)
```

#  プロジェクト作成

```
mkdir hello-jungle
cd hello-jungle
forge init
```




# 参考文献

 * [Soneiumのノードを稼働させる](https://github.com/AstarPunks/AstarPunks/wiki/Soneium%E3%81%AE%E3%83%8E%E3%83%BC%E3%83%89%E3%82%92%E7%A8%BC%E5%83%8D%E3%81%95%E3%81%9B%E3%82%8B)
 * https://getfoundry.sh/


