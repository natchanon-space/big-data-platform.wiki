# Before We Start

## Create User for Hadoop

Add new user
```
sudo adduser hadoop
```

Setup SSH key
```
su - hadoop
ssh-keygen -t rsa -P '' -f ~/.ssh/id_rsa
cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys
chmod 0600 ~/.ssh/authorized_keys
```

Connect to Localhost and exit
```
ssh localhost
exit
```
[What actually happends when `ssh localhost` is executed.](https://stackoverflow.com/questions/21926323/what-actually-happens-when-ssh-localhost-command-is-executed)

Now, we should be ready to move on!
