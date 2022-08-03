**Experiencing high latency!**

:warning:  Check **Tor's IP Endpoint**. :angry:

<details><summary>Expand To Check Dashboard</summary>
<br>

Test Latency: `time toriptables2.py --ip`

| Status | Active | IP API Endpoint | Failover | Method | 
| :---: | :---: | --- |:---: | --- |
| :green_circle: | [Yes](https://github.com/ruped24/toriptables2/blob/445243868ec73c3186529241ea1312fc856f62d0/toriptables2.py#L106) | https://check.torproject.org/api/ip |:white_check_mark: | <ul><li>- [ ] cURL</li><li> - [x] JSON</li><li>- [ ] WGET</li></ul> |
| :green_circle: | [Yes](https://github.com/ruped24/toriptables2/blob/445243868ec73c3186529241ea1312fc856f62d0/toriptables2.py#L114) |  https://ifconfig.me |:heavy_check_mark: |  <ul><li>- [ ] cURL</li><li> - [ ] JSON</li><li>- [x] WGET</li></ul> |

</details>

---

**No Python dependencies:** :smiley: 

**[tor_ip_switcher ELF 64-bit one file executable](https://github.com/ruped24/tor_ip_switcher/releases/tag/v2.7)**

---

**Note Python dependencies:**

`
sudo python3 tips_setup.py
`

`
python2 tor_ip_switcher.py 
`

***

## Dependencies:
<details><summary>Expand for dependencies</summary>
<br>

```
apt install tor python-tk
```

```bash
git clone https://github.com/ruped24/toriptables2
```
</details>

---

## Start Errors:
<details><summary>Expand for start errors</summary>

### ~~[[Fixed]](https://github.com/ruped24/tor_ip_switcher/commit/d4df974fd625c542d517dcf4e9cd9eefd3cbac88)~~
```
[11:11:50] TOR Switcher starting.
[11:11:50] AUTHENTICATE accepted.
[11:11:51] There was an error: Extra data: line 1 column 7 - line 1 column 14 (char 6 - 13).
[11:11:51] Quitting.
```
### The Fix:
* Upgrade to the latest version of [tor_ip_switcher.py](https://github.com/ruped24/tor_ip_switcher). 

* **Updated Saturday 30 May 2020, 3:37 PM UTC**.


### Error:
```
[12:38:08] TOR Switcher starting.
[12:38:08] There was an error!
[12:38:08] Quitting.
```
### The Fix:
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

* Use the automated script [tips_setup.py](https://github.com/ruped24/tor_ip_switcher) to reset the password.

* When creating a "password with spaces", put "quotes" around it.

* Or likely a [PEBKAC](https://en.wikipedia.org/wiki/User_error) issue.

</details>

***
## Iptables Failed to initialize nft:
<details><summary>Expand for iptables failed to initialize nft</summary>
<br>

[► TorIptables2 Failed to initialize nft](https://github.com/ruped24/tor_ip_switcher/issues/3)

</details>

***
## Frequently Asked Questions:
<details><summary>Expand for Frequently Asked Questions</summary>

## FAQ:

> Why do I sometimes get a repeat IP address when set to _5_ seconds.

 In my testing, _7_ seconds seems to be the threshold. Ymmv (Your mileage may vary).

> It states "works with toriptables2". Can it work with any tor anonymizer?

 The short answer is yes. But, I have only tested and can support toriptables2 and [KillChain](https://github.com/ruped24/killchain).

> Does it work on Windows?

 Only if the ControlPort and Hash-Password are setup correctly. It has been only tested on Linux.

> Can the tips_setup.py script work on Windows.

 No. The "tips_setup" script is Linux only.

</details>

---

```diff
! tor_ip_switcher-x86_64.AppImage is now available.
```
