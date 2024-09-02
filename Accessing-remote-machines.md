We currently have set up several machines and virtual machines in the department which can be used 
* Accessing DIDE network
* Running tasks which require large amounts of RAM - note for any really big jobs you should use the cluster

## Servers

| Machine | OS      | RAM | Usage  | Concurrent users |
|---------|---------|-----|--------|------------------|
|wpia-pocatello|Ubuntu 18|64   |CLI only|No limit     |
|wpia-wendell|Windows server 2019 (like Windows 10)|64|Desktop|2|
|wpia-dide269|Mac OS X|?  |Desktop |No limit          |

## Accessing windows server

* Tell Mantra your DIDE username, he will add you onto the machine. Your DIDE username is usually the same as the username you use to login to teams, email or onto the library computers. It's possible it is different though, so let me know if that doesn't work. For example mine is mkusumga, Rachel's is rte16, Oli's is os210.
* Follow the instructions here to [setup zscaler to connect to remote desktop](https://mrcdata.dide.ic.ac.uk/wiki/index.php/Remote_access_to_DIDE#Remote_Access_to_your_Windows_DIDE_Desktop_via_ZScaler). Use the name of the windows machine from the table above qualified with the DIDE domain e.g. `wpia-wendell.dide.ic.ac.uk`.

When using windows server please logout when finished as only limited number of people can use the machine at the same time.

## Accessing linux server via ssh

This needs to be run from a machine on the DIDE network. This can be a machine in the department or your laptop with Zscaler running. See instructions on https://mrcdata.dide.ic.ac.uk/wiki/index.php/Remote_access_to_DIDE/ for how to get remote access to DIDE.

Once you have access to the DIDE network these instructions can be followed.

1. (If you do not have one already) generate an ssh key on the gateway or your machine
   1. Open terminal (on mac, linux) or git bash (on windows)
   1. Run `ssh-keygen` (if not installed see https://stackoverflow.com/questions/10146398/ssh-keygen-is-not-recognized-as-an-internal-or-external-command)
   1. Leave first prompt empty, set a password when prompted
   1. ssh public key should be generated at /C/Users/YourUserName/.ssh/id_rsa.pub (note you should never share your private key - only the public key)
1. Send Mantra the public ssh key to be added to the server and ask him to setup a user account for you
1. Unlock ssh key using `ssh-add -t 8h` and enter your ssh password when prompted (can alternatively do a longer/shorter time period)
1. ssh onto the machine using `ssh <user>@<machine>.dide.ic.ac.uk` e.g. `ssh mantra@wpia-pocatello.dide.ic.ac.uk`
1. On first login you will be prompted to accept the ECDSA fingerprint and add the machine to the list of known hosts

### Using ssh config
You can also make this a bit quicker by adding an ssh config. This is a file that exists at `/C/Users/YourUserName/.ssh/config` - you can create it if it doesn't exist. Add lines like

```
Host pocatello
  HostName wpia-pocatello.dide.ic.ac.uk
  User mantra
```

you can then ssh onto the machine via `ssh pocatello`.

## Accessing Mac

​​​​​​​For Mac OS X, Jeff's desktop in the office is available for remote desktop (vnc://<user>@wpia-dide269.dide.ic.ac.uk) or SSH (ssh <user>@wpia-dide269.dide.ic.ac.uk) connection. This is not integrated with the DIDE user account; contact Jeff to create a user account if needed.