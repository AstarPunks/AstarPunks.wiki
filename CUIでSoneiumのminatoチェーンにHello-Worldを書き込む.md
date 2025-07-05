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

#  Hello Jungleプロジェクト作成

```
root@minato:~# mkdir hello-jungle
root@minato:~# cd hello-jungle
root@minato:~/hello-jungle# forge init
root@minato:~/hello-jungle# tree
.
├── README.md
├── foundry.toml
├── lib
│   └── forge-std
│       ├── CONTRIBUTING.md
│       ├── LICENSE-APACHE
│       ├── LICENSE-MIT
│       ├── README.md
│       ├── foundry.toml
│       ├── package.json
│       ├── scripts
│       │   └── vm.py
│       ├── src
│       │   ├── Base.sol
│       │   ├── Script.sol
│       │   ├── StdAssertions.sol
│       │   ├── StdChains.sol
│       │   ├── StdCheats.sol
│       │   ├── StdConstants.sol
│       │   ├── StdError.sol
│       │   ├── StdInvariant.sol
│       │   ├── StdJson.sol
│       │   ├── StdMath.sol
│       │   ├── StdStorage.sol
│       │   ├── StdStyle.sol
│       │   ├── StdToml.sol
│       │   ├── StdUtils.sol
│       │   ├── Test.sol
│       │   ├── Vm.sol
│       │   ├── console.sol
│       │   ├── console2.sol
│       │   ├── interfaces
│       │   │   ├── IERC1155.sol
│       │   │   ├── IERC165.sol
│       │   │   ├── IERC20.sol
│       │   │   ├── IERC4626.sol
│       │   │   ├── IERC6909.sol
│       │   │   ├── IERC721.sol
│       │   │   ├── IERC7540.sol
│       │   │   ├── IERC7575.sol
│       │   │   └── IMulticall3.sol
│       │   └── safeconsole.sol
│       └── test
│           ├── CommonBase.t.sol
│           ├── StdAssertions.t.sol
│           ├── StdChains.t.sol
│           ├── StdCheats.t.sol
│           ├── StdConstants.t.sol
│           ├── StdError.t.sol
│           ├── StdJson.t.sol
│           ├── StdMath.t.sol
│           ├── StdStorage.t.sol
│           ├── StdStyle.t.sol
│           ├── StdToml.t.sol
│           ├── StdUtils.t.sol
│           ├── Vm.t.sol
│           ├── compilation
│           │   ├── CompilationScript.sol
│           │   ├── CompilationScriptBase.sol
│           │   ├── CompilationTest.sol
│           │   └── CompilationTestBase.sol
│           └── fixtures
│               ├── broadcast.log.json
│               ├── test.json
│               └── test.toml
├── script
│   └── Counter.s.sol
├── src
│   └── Counter.sol
└── test
    └── Counter.t.sol

12 directories, 60 files
```

# Hello Worldコントラクトの作成

```
root@minato:~/hello-jungle# ls -l src/HelloWorld.sol
ls: cannot access 'src/HelloWorld.sol': No such file or directory
root@minato:~/hello-jungle# cat > src/HelloWorld.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract HelloWorld {
    string public message;

    constructor(string memory _msg) {
        message = _msg;
    }

    function setMessage(string memory _msg) public {
        message = _msg;
    }

    function getMessage() public view returns (string memory) {
        return message;
    }
}
^C
```

# Hello Jungleと書き込むスクリプトを作成

```
root@minato:~/hello-jungle# cat > script/DeployHelloWorld.s.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "forge-std/Script.sol";
import "../src/HelloWorld.sol";

contract DeployHelloWorld is Script {
    function run() external {
        vm.startBroadcast();
        new HelloWorld("Hello Jungle");
        vm.stopBroadcast();
    }
}
^C
```

# op-geth にアカウントを作成

## op-gethノードのコンテナに入る

```
root@minato:~# cd soneium-minato-node/
root@minato:~/soneium-minato-node# docker exec -it soneium-minato-node-op-geth-minato-1 sh
/ # ps
PID   USER     TIME  COMMAND
    1 root      0:18 geth --datadir=/data/optimism --http --http.corsdomain=* --http.vhosts=* --http.addr=0.0.0.0 --http.api=web3,debug,eth,t
   37 root      0:00 sh
   43 root      0:00 ps
/ #
```

## op-gethノードにアカウントを作成する

```
/ # geth account new --datadir /data/optimism
INFO [07-05|14:06:01.741] Maximum peer count                       ETH=50 total=50
INFO [07-05|14:06:01.744] Smartcard socket not found, disabling    err="stat /run/pcscd/pcscd.comm: no such file or directory"
Your new account is locked with a password. Please give a password. Do not forget this password.
Password:
Repeat password:

Your new key was generated

Public address of the key:   0x03E4f3D3f8C36eDe7fB5c3D532bCf4d4729266a2
Path of the secret key file: /data/optimism/keystore/UTC--2025-07-05T14-06-25.408443251Z--03e4f3d3f8c36ede7fb5c3d532bcf4d4729266a2

- You can share your public address with anyone. Others need it to interact with you.
- You must NEVER share the secret key with anyone! The key controls access to your funds!
- You must BACKUP your key file! Without the key, it's impossible to access account funds!
- You must REMEMBER your password! Without the password, it's impossible to decrypt the key!
```

パスワードは'HelloJungle!'を設定

# GethコンソールでETH送金

## Gethコンソールに入る

```
root@minato:~/soneium-minato-node# docker exec -it soneium-minato-node-op-geth-minato-1 geth attach /data/optimism/geth.ipc
Welcome to the Geth JavaScript console!

instance: Geth/v1.101503.2-stable-37be9e05/linux-amd64/go1.24.2
at block: 0 (Fri Aug 09 2024 09:05:36 GMT+0000 (UTC))
 datadir: /data/optimism
 modules: admin:1.0 debug:1.0 engine:1.0 eth:1.0 miner:1.0 net:1.0 rpc:1.0 txpool:1.0 web3:1.0

To exit, press ctrl-d or type exit
>
```

## アカウントの一覧を確認

```
> eth.accounts
["0x03e4f3d3f8c36ede7fb5c3d532bcf4d4729266a2"]
```
## アカウントの残高を確認

```
> web3.fromWei(eth.getBalance(eth.accounts[0]), "ether")
0
```






# 参考文献

 * [Soneiumのノードを稼働させる](https://github.com/AstarPunks/AstarPunks/wiki/Soneium%E3%81%AE%E3%83%8E%E3%83%BC%E3%83%89%E3%82%92%E7%A8%BC%E5%83%8D%E3%81%95%E3%81%9B%E3%82%8B)
 * https://getfoundry.sh/


