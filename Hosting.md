# DISCLAIMER: 
This page was stolen from [Rubbergoddess](https://github.com/sinus-x/rubbergoddess).
I do not understand this stuff well enough and plan to revisit it later

# Hosting

The `resources` folder has the files neccesary for running the bot as a service. The setup is different for Docker and standalone hosting with systemd management, as well as for running without it.

## Docker
All you have to do is to execute one `docker-compose` command. 

```bash
docker-compose down && docker-compose up --build
```


## Standalone
If none of options below suits you, you can run the bot directly with `nohup`. `resources/amadeus.sh` is a wrapper for this kind of situation.

Note that this script was once written and has not been tested since.
