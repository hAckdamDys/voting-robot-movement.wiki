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
cd ~/go/src/github.com/hAckdamDys/voting-robot-movement
go run main/main.go
```

4. You can tweak your voting server with these parameters
* **port**=_what port webserver should run on, default 8080_
* **method**=_one method from below_
* * avg -> default method -> changes votes to (left wheel power|right wheel power) speed, for example left vote = (-1|1) speed
* * * forward = (1|1) , backward = (-1|-1)
* * * left = (-1|1), right = (1|-1)
* * * idle/brake = (+1 towards 0 value | +1 towards 0 value)
* * single -> most voted movement is choosen
* **wait**=_how many miliseconds between reset/decrease of votes, default 2000_
* **steploss**=_how many votes decreases per every wait period, default 10_
* Multiplication for avg method votes, default 1:
* * **multspeed**=_forward,backward votes become (multspeed|multspeed) (-multspeed|-multspeed)_
* * **multsteer**=_left,right votes become (-multsteer|multsteer) (multsteer|-multsteer)_
* * **multbrake**=_idle/brake become (+multbrake towards 0 value | +multbrake towards 0 value)_
* Example command with all parameters
```console
go run main/main.go --port=80 --method=avg --wait=3000 --steploss=30 --multspeed=20 --multsteer=30 --multbrake=50
```
5. Setup your environment:
* either your robot joins the same network on wifi where your phone runs webpage
* or you share hotspot from your phone and let others join it and [share bluetooth network](https://smallbusiness.chron.com/share-internet-bluetooth-58494.html) to robot if he cannot connect to your hotspot other way

6. When your web server is on and your port is not blocked by any firewall:
* voters can vote on http://\<your address\>:\<your port\>
* your robot can get commands on http://\<your address\>:\<your port\>/getCommand

7. Common problems:
* if you can't see voting page on http://\<your address\>:\<your port\> make sure firewall doesn't block it and your voters are on the same network
* if your robot can't see commands on getCommand make sure they are inside same network, you use good ip address and port, and firewall doesn't block it

8. Experimental:
* go run experimental/main.go
* addr/getCommand is now refreshed during every vote
* every (wait) miliseconds steploss amount of votes are multiplied by mult values for appropriate kind