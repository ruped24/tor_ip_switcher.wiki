**[Dependencies:](https://github.com/ruped24/toriptables2#toriptables2)**

1. `apt install tor python-tk`

`  `[2](https://github.com/ruped24/toriptables2/wiki/Optional-Installation-methods-for-toriptables2.py#executing-toriptables2py-as-a-standalone-executable). ` git clone https://github.com/ruped24/toriptables2`


[**Installation after downloading or cloning**](https://github.com/ruped24/tor_ip_switcher/blob/master/README.md#setup-controlport)

1. `sudo cp -var tor_ip_switcher.py /usr/local/bin/`

1. `cd /usr/local/bin`

1. `sudo chown root.root tor_ip_switcher.py`

1. `sudo chmod +x tor_ip_switcher.py`

1. `cd ~`

***

[**Running tips_setup configuration script:**](https://drive.google.com/file/d/16YmyR4qVzEFOUSDhbPIeX-nzOPoKMszH/view)

```python
sudo python tips_setup.py "password"
```
`[?] Gathering torrc config information [?]`

 `[✔] Tor Config: Reloaded`

 `[✔] ControlPort 9051: Enabled`

 `[✔] HashedControlPassword: Enabled`

 `[✔] /etc/tor/torrc: Updated successfully`

 `[✙] Password set to: password`

 `[✙] HashedControlPassword: 16:9FDCE72FFBEB724D60D36D42C4CE483856C3EADEDD67995E1304230D86`

