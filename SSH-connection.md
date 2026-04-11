# Add IP to whitelist

The first step you need to verify is that you IP address is whitelisted on cpanel.

To do so you can go to `Autorisation SSH` in cpanel.

You then see the list of the autorized ip, to autorize your own clique on `Ajouter une autorisation`
<img width="2250" height="1101" alt="image" src="https://github.com/user-attachments/assets/49fe79bb-a75e-4589-9ed8-ad15583d5b00" />

# Connect via ssh to your server

## Linux and mac
You can either connect via ssh to your server, if on linux or mac : 

`ssh username.odns.fr -l username`

## Windows
You can use putty, here is a tutorial :

[Tutorial](https://help.ovhcloud.com/csm/en-web-hosting-putty-windows?id=kb_article_view&sysparm_article=KB0053121)

# Troubleshooting
I'm the command doesn't respond or stays blank, it means that you cannot find the host. This means either your internet connection is down or that the server drops your requests because your are not autorized. To check and fix the later if the later go back to [add-ip-to-whitelist](https://github.com/Melomania-be/documentation/wiki/SSH-connection#add-ip-to-whitelist).