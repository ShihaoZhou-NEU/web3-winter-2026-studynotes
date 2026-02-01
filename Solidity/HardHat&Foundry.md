## Hardhat

需要安装 Node.js

安装 Hardhat `npm install --save-dev hardhat`

在项目目录启动 Hardhat：

`npx hardhat --init`

现在已经 3.0 了，但为了稳定运行，我选择了 2.0

选择 JavaScript with Ethers

启动本地链（保持一直开启）

`npx hardhat node`

之后跟着教程做没有什么问题

## Foundry

主要是安装的网络问题

```bash
export https_proxy=http://127.0.0.1:<VPN Port>
export http_proxy=http://127.0.0.1:<VPN Port>
```

有可能需要安装 `libusb`：

`brew install libusb` ，其中有可能需要更新 `brew` ，使用 `brew update`

之后按照教程一步一步完成，其中存放私钥的方式可以使用如下：

```bash
cast wallet import my-account --interactive
# 相当于创建一个 account 来存放私钥，每次调用需要输入密码
# --account my-account 作为参数在需要输入私钥的地方
```