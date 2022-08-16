:stop_sign:  **[Experiencing high latency?](https://gitlab.torproject.org/tpo/tpa/team/-/issues/40842)**

:warning:  Check **Tor's IP Endpoint**. :angry:

<details><summary>Expand To Check Dashboard</summary>
<br>

Test Latency: `time toriptables2.py --ip`

| Status | Active | IP API Endpoint | Failover | Method | 
| :---: | :---: | --- |:---: | --- |
| :green_circle: | [Yes](https://github.com/ruped24/tor_ip_switcher/blob/67d3b8855e070a78350dd9b03730776941f478d7/tor_ip_switcher.py#L120) | https://check.torproject.org/api/ip |:white_check_mark: | <ul><li>- [ ] cURL</li><li> - [x] JSON</li><li>- [ ] WGET</li></ul> |
| :green_circle: | [Yes](https://github.com/ruped24/tor_ip_switcher/blob/67d3b8855e070a78350dd9b03730776941f478d7/tor_ip_switcher.py#L122) |  https://ifconfig.me |:heavy_check_mark: |  <ul><li>- [ ] cURL</li><li> - [ ] JSON</li><li>- [x] WGET</li></ul> |

</details>

---

**No Python dependencies:**

**[tor_ip_switcher ELF 64-bit one file executable](https://github.com/ruped24/tor_ip_switcher/releases/tag/v2.7)**

---

### Dependencies:
<details><summary>Expand for dependencies</summary>
<br>

```bash
apt install tor python-tk
```

```bash
git clone https://github.com/ruped24/toriptables2
```

**Python version dependencies:**

`
sudo python3 tips_setup.py
`

`
python2 tor_ip_switcher.py 
`

</details>

---

### Start Errors:
<details><summary>Expand for start errors</summary>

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
