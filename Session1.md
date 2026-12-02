# Incus Session 1

DATE: 12/01/2026
TIME: 17:09
OS: Arch Linux

This is a homelab experiemnt using CLI tools for networking
In this case, all the commands will be in a file called 'commands.txt'
and see how they connect and interact 

## Init
Incus has automatic assistants to begun machines in minimal mode
with the command --minimal 'cause I only have 8 GB of RAM, in my case
it didn't work at first time so I added sudo to the command number 4

To verificate the process is going right, you'll have to execute the command 5
and it has to show you a list of the networkign services, among them, 'incusbr0'
Incus has some network nodes ready to use them, so I opened another terminal in other workspace
so use the function 'exec' of Incus. First, you have to install instances in incus
You can watch the instances with the command 8

**NOTE**: If the commands with incus gives errors, add sudo to them. I decided put them
in another file 'cause are too many commands

Create a new instance with the command 9, add the name you want
if the launching has problems, use the command 10 to add the subuid range to subgid
for root privileges. Restart Incus with systemctl and try again. In my case, it works

Once you have enter to the Debian shell with the command 7, it should show this

> root@my-debian:~#


Then, I created the alpine instance. I begun with Debian updating the packages list
and installing htop, so it works. You can watch the instances' IpP with the commad 11;1
, the next test it's with Nmap and it was curios, so I installed Nmap in Debian
to scan alpine and it didn't show anything
To watch if there's data traffic between the instances, I decided to use tcpdump
To generate the traffic, I execute curl in the Debian instance and the traffics appeared in the CLI 
with the tool listening
The, I installed htop in alpine with the command 19
To stop the incus instances, only run the commands 20 and 21
