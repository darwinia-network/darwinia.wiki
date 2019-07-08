# How to upgrade In darwinia

> 测试网代号：Darwinia POC-1 Testnet - trilobita
>
> 日期： 2019. 7. 8

## 0. 为什么要升级

官网浏览器polkadot.js.org/app升级之后，升级了链状态的读取前缀，和当前trilobita无法兼容，为了方便新加入的测试节点进行链上交易和查询，因此进行本次升级。



## 1. 什么人需要升级

已经启动客户端的节点。对于2019.7.9及之后启动节点的验证/同步节点，已经运行的是最新版客户端了，无需升级。



## 2. 如何升级

升级过程很简单，如下：

1. 下载最新版对应操作系统的可执行文件（下载地址：https://github.com/darwinia-network/darwinia/releases/tag/v0.2），并解压缩。

2. kill当前的darwinia进程

   ```bash
   ps -ef |grep darwinia
   # 显示当前进程号
   kill <当前进程号>
   ```

3. 在最新版可执行文件的同级目录下执行：

   ```bash
   ./darwinia \
   --base-path /tmp/xxx \
   --key <your sessionkey> \
   --validator \
   --bootnodes /ip4/121.199.60.87/tcp/20222/p2p/QmcqezCQijVrH6ipNvooEdfTG5HYSmfquxZ8n1iASoe6kL \
   --port 20222 \
   --name YourLovelyName \
   --rpc-external \
   --ws-external 
   ```

   参数说明：

   ```bash
   base-path: 保存链数据的地址
   key: 之前已经绑定过的sessionkey 
   port: p2p端口
   validator： 成为验证人
   name： 在telemetry中显示的名字，随便写一个
   rpc-external： 暴露rpc端口 (可以不填)
   ws-external： 暴露ws端口(可以不填)
   bootnodes: 连接的节点(/ip4/121.199.60.87/tcp/20222/p2p/QmcqezCQijVrH6ipNvooEdfTG5HYSmfquxZ8n1iASoe6kL)
   ```

   

### 3. 如何确认升级成功

查看控制台日志，如果打印：

```bash
Thread 'main-tokio-1' panicked at 'Storage root must match that calculated.', /Users/denny/.cargo/git/checkouts/substrate-7e08433d4c370a21/277e2f9/srml/executive/src/lib.rs:325

This is a bug. Please report it at:

	https://github.com/darwinia-network/darwinia/issues/new
```

则说明使用的还是旧版本的可执行文件，如果控制台未打印如上内容并且持续imort最新块，就表示升级成功。



## 4. 不升级会分叉么

不升级也不会分叉，但是会增加漏块的几率。