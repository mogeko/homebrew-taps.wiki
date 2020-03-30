> <http://forums.mydigitallife.info/threads/50234><br>
> Github: [Wind4/vlmcsd](https://github.com/Wind4/vlmcsd)<br>
> Author: [Wind4](https://github.com/Wind4)<br>
> Version: svn1113<br>

**vlmcsd** is a fully Microsoft compatible KMS server that provides product activation services to clients. It is meant as a drop-in replacement for a Microsoft KMS server (Windows computer with KMS key entered). It currently supports KMS protocol versions 4, 5 and 6.

**vlmcsd** is designed to run on POSIX compatible operating systens. It only requires a basic C library with a BSD-style sockets API and either **fork**(2) or **pthreads**(7). That allows it to run on most embedded systems like routers, NASes, mobile phones, tablets, TVs, settop boxes, etc. Some efforts have been made that it also runs on Windows.

Although **vlmcsd** does neither require an activation key nor a payment to anyone, it is not meant to run illegal copies of Windows. Its purpose is to ensure that owners of legal copies can use their software without restrictions, e.g. if you buy a new computer or motherboard and your key will be refused activation from Microsoft servers due to hardware changes.

**vlmcsd** may be started via an internet superserver like **inetd**(8) or **xinetd**(8) as well as an advanced init system like **systemd**(8) or **launchd**(8) using socket based activation. If **vlmcsd** detects that **stdin**(3) is a socket, it assumes that there is already a connected client on stdin that wants to be activated.

All options that control setting up listening sockets will be ignored when in inetd mode. The sockets will be set up by your internet superserver. You also cannot limit the number of simultanous clients (option -m). You need to configure the limit in your internet superserver.

The followong features that require that vlmcsd is permanently loaded will not work if started from an internet super server:

- You cannot maintain a client list (option **-M1**)
- EPID Randomization Level 1 (option **-r1**) works like Level 2 (**-r2**). You may want to use Level 0 (**-r0**) or custom EPIDs (options **-w**, **-G**, **-0**, **-3** and **-6**) instead.

## Install

```
brew install vlmcsd
```

## Usage
### 基本使用

启动 vlmcsd (端口默为 1688):

```
vlmcsd
```

测试是否启动成功:

```
vlmcs
```

### 更多操作

更多操作请参考 `man` 手册。

查看 `vlmcsd` 的相关手册：

```
man 8 vlmcsd
```

查看 `vlmcs` 的相关手册：

```
man 1 vlmcs
```

查看 KMS 的相关手册：

```
man 7 vlmcs
```