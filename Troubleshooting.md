
## Troubleshooting Start Errors
***

### Dependencies:
```
apt install tor python-tk
```

```bash
git clone https://github.com/ruped24/toriptables2
```

### Error:
```
[12:38:08] TOR Switcher starting.
[12:38:08] There was an error!
[12:38:08] Quitting.
```
### The Fix:
* Upgrade to the latest version of [tor_ip_switcher.py](https://github.com/ruped24/tor_ip_switcher).
* Tor service is not running. Start [toriptables2.py](https://github.com/ruped24/toriptables2/wiki/Optional-installation-methods-for-toriptables2.py#executing-toriptables2py-as-a-standalone-executable).
* Setup the [ControlPort](https://github.com/ruped24/tor_ip_switcher#setup-controlport) and HashControlPassword.
* Purge and re-install _tor_. toriptables2 needs the stock [/etc/tor/torrc](https://github.com/torproject/tor/blob/ac44e70ffc047941d196596dd651019c054b7faf/src/config/torrc.sample.in) to work properly.

### Error:
```
[12:40:34] TOR Switcher starting.
[12:40:34] Control responded,
Incorrect password: "passowrd"
[12:40:34] Quitting.
```

### The Fix:

* Use the automated script [tips_setup.py](https://github.com/ruped24/tor_ip_switcher/wiki/Tor-IP-Switcher-installation) to reset the password.

* When creating a "password with spaces", put "quotes" around it.

* Or likely a [PEBKAC](https://en.wikipedia.org/wiki/User_error) issue.

***
## Frequently Asked Questions:
Q. Why do I sometimes get a repeat IP address when set to _5_ seconds.

A . In my testing (with [tips](https://github.com/ruped24/tor_ip_switcher#tor_ip_switcher) + tweaks), _7_ seconds seems to be the threshold. Ymmv (Your mileage may vary).

Q. It states "works with toriptables2". Can it work with any tor anonymizer?

A. The short answer is yes. But, I have only tested and can support toriptables2 and [KillChain](https://github.com/ruped24/killchain).

Q. Does it work on Windows?

A. Only if the ControlPort and Hash-Password are setup correctly. It has been only tested on Linux.

Q. Can the tips_setup.py script work on Windows.

A. No. The "tips" setup script is Linux only.

Q. Is there another way to set Tor's IP address changing interval without using tor_ip_switcher?

A. Yes. See Advance tweaks below.  Note: "Looks like it's got a [10-second minimum](https://trac.torproject.org/projects/tor/ticket/5259#comment:1)"., Ymmv.
***
## Advance tweaks for geeks:
To make Tor automatically change your IP address every 60 seconds.

**Append the following lines below in /etc/tor/torrc:**

* Don't forget to send tor's daemon process SIGHUP to reload the configuration.

```
## If 0, CircuitBuildTimeout adaptive learning is disabled. (Default: 1)
LearnCircuitBuildTimeout 0

## Circuit that was first used at most NUM seconds ago
MaxCircuitDirtiness 60

## Every NUM seconds consider whether to build a new circuit
NewCircuitPeriod 60
```
#### Trust, but verify.