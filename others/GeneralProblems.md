# General Problems

## `<user>` is not in the sudoers file.

![problem](/images/others/sudoers-permission.png)
[Original Answer](https://stackoverflow.com/questions/47806576/linux-username-is-not-in-the-sudoers-file-this-incident-will-be-reported)

Connect to `root` and then use this command
```bash
sudo usermod -a -G sudo <user>
```

Alternatively, connect to `root` and then edit `/etc/suders` by adding the following line after `root` user as follows:
```sh
# User privilege specification
root    ALL=(ALL:ALL) ALL
<user>  ALL=(ALL:ALL) ALL # add this
```
---

## VM cannot access to the internets

If we try to `ping www.google.com` and lose all the packages or cannot download files with `wget`, then our VM cannot access the internet.

To solve this problem, make sure we connect to the `ku` wiki with our VM's IP address. If we connect it correctly, the result will look like this, and we will be able to connect our VM to the internet.

![ans](/images/others/vm-connection-example.png)

---