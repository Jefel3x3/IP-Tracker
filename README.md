## AVAILABLE ON

* Termux
* Windows

### TESTED ON

* Termux

### REQUIREMENTS

* internet
* storage 400 MB
* python

## FEATURES

* [+] Approximate location (city level, based on the ISP)
* [+] Updated maintainence !
* [+] Ip lookup
* [+] Easy for Beginners !

## INSTALLATION [Termux]

* `apt-get update -y`
* `apt-get upgrade -y`
* `pkg install python -y`
* `pkg install git -y`
* `pip install requests`
* `git clone https://github.com/Jefel3x3/IP-Tracker`
* `cd IP-Tracker`
* `python iptracker.py -v <ip address>`

## INSTALLATION [Windows]

Install Python and git, then run:

* `pip install requests`
* `git clone https://github.com/Jefel3x3/IP-Tracker`
* `cd IP-Tracker`
* `python iptracker.py -v <ip address>`

```
ex:- python iptracker.py -v 8.8.8.8
```

Only public IP addresses work. Private ones such as `127.0.0.1` or `192.168.x.x` have no location.

## USAGE OPTIONS

* `-v <ip address>` : the IP address to look up (required)
* `-h` : show help
