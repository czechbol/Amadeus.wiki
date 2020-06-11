## Setting up the `amadeus` user
First, we have to create a user the bot will be run under.
```bash
sudo useradd amadeus
sudo passwd amadeus # password: amadeus
sudo mkdir /home/amadeus
cd /home/amadeus
touch .hushlogin
```

Second step is installing essential tools:
```bash
sudo apt install sudo openssh-server git
sudo systemctl start sshd
```

We need to give control to the created user to set up the bot directory.
```bash
chown -R amadeus:amadeus /home/amadeus
su amadeus
cd ~
```
Next step is [running the bot](https://github.com/Czechbol/Amadeus/wiki/Running-the-bot).