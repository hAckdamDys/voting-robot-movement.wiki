# How to setup voting system on phone

This tutorial does **not** need phone to be rooted :)

1. Install termux which is terminal for phone from google play or visit their page. [termux.com](https://termux.com)

2. Inside termux we need to install golang language and github, then get this repo which we do simply with these commands:
```console
pkg install git
pkg install golang
export GOPATH=/data/data/com.termux/files/home/go
go get -u -v github.com/hAckdamDys/voting-robot-movement
```

3. Now in order to start web server you need to open termux and run server:
```console
cd /data/data/com.termux/files/home/go/src/github.com/hAckdamDys/voting-robot-movement
```

```