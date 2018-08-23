
## [Installation after downloading or cloning](https://github.com/ruped24/tor_ip_switcher/blob/master/README.md#setup-controlport) ##

1. `sudo cp -var tor_ip_switcher.py /usr/local/bin/`

1. `cd /usr/local/bin`

1. `sudo chown root.root tor_ip_switcher.py`

1. `sudo chmod +x tor_ip_switcher.py`

1. `cd ~`

***

[**Running tips_setup configuration script:**](https://drive.google.com/file/d/16YmyR4qVzEFOUSDhbPIeX-nzOPoKMszH/view)

`[!] Usage: tips_setup.py <your_new_password>`

```python
sudo python tips_setup.py "password"
```

` [✔] Tor config: Reloaded`
 
 `[✔] ControlPort: Enabled`
 
 `[✔] ControlHashedPassword: Enabled`
 
 `[✔] /etc/tor/torrc updated successfully!`
 
 `[✙] Password set to: password`
 
 `[✙] ControlHashedPassword: 16:421053E8E318398360201C8C98A641812BACF66404209B7CD9BA6F2408`

