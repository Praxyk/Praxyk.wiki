#### Overview
The devops_client program is a python script that wraps around the DevOps API and simplifies the task of managing virtual machines and snapshots of them. 

**Requirements**
 * Operating System - POSIX Compliant (I think, haven't actually tested on OSX yet)
 * Account - You need a username and initial password from me, you will use this to log-in the first time.
 * Python 2.7 and the requests library. You should have it by default.

#### Quick Start
Run the following commands in a terminal to get the script up and running.

```sh
curl https://raw.githubusercontent.com/jhallard/praxyk/devops/devops/client/devops_client.py ~/.devops_client
sudo ln -s ~/.devops_client /usr/bin/devops_client
mkdir -p ~/.praxykdevops/client/
devops_client setup
```

The program will now launch and will start by asking you for your username and password, enter the values I sent you. You will then be prompted to change your password, give a password that is more than 6 characters but otherwise has no restrictions. You will then be prompted to setup SSHKeys. It is highly recommended you do this now, if you can't you can always run this script later and skip the password-change step.

When setting up ssh-keys, it will first look for a key at `~/.ssh/id_rsa`. If one exists, it will ask you if you want to use this one. Choose yes if you are sure you remember the password for this key. Otherwise, you will be asked if you want to generate a new key. It is recommended that you do this, it will generate a new key pair for you (stored in `~/.ssh`) and load the public key into the DevOps database. If you don't choose either of these options, you can give the full path to an already existing key in your system for it to use.

SSHKeys are important because your public key gets uploaded to every VM that you make, which allows you to login immediately using only the password for the key. If you don't have ssh-keys set up, a root password will be emailed to my personal email and I'll have to forward it to you, which is a pain. 

After you have the your ssh-key setup the script will exit and you will be set to make some virtual machines.

#### Commands

All commands have the following structure
```sh
devops_client $action [$noun]
```

Valid actions are [setup, login, create, destroy, get, update]. Valid nouns are [user, users, instance, instances, snapshot, snapshots]. A noun is required for all actions except for login and setup.

**Setup Action**
```sh
devops_client setup
```

This will walk you through the act of setting up your account, you can skip the password changing and jump right to the ssh-key setup if you want to. If you ever need to add another SSH key do it by calling setup.

**Login Action**
```sh
devops_client login
```

Calling the above command will prompt you for your username (or will auto-grab it if it is cached) and your password (never cached obviously), send this info to the server, and will get you an access token. Tokens expire every 24 hours so expect to call this once a day. The token that is returned is auto-saved in your config file so you don't have to worry about doing anything with it.


#### The Good Stuff
Now that you set up your account, changed your password, and added ssh-keys (you did add ssh-keys for your account, right? right??), you can make some VMs!

Let's start with a simple command.

```sh
devops_client get user
```

This will ask you which user you want to view (give your own username), and then will return something like this

```sh
User Shaftoe Info : 
Email : bobby@shaftoe.com 
Instances Running : 2
Instances : [5122149, 67145632]
```

The list of numbers is a list of VM instance IDs owned by that user. Let's get more information on an instance.

```sh
devops_client get instance
```
You will be prompted to select from a list of instance names, choose any one you like. After you choose, you'll see something like 

```sh
Instance Name  : the-test-server-1
Inst ID : 8123394 
Inst IP : 112.109.164.114
Inst Status : active
Inst Creator: root
Created At : 2015-10-02 21:52:12
```


#### Help
If you ever need help with the script, you can run 
```sh
devops_client -h
```

Which will output the following
```sh
$ devops_client -h       
usage: devops_client [-h] [--root] action [noun] [specifics [specifics ...]]

This script is the client-side bindings for the Praxyk DevOps API. It uses the
requests python library to wrap around the exposed API and simplify the
management of virtual machines and their images on the command line. All calls
to the API must be done with tokens, to get a token, you must log in. The
token will remain valid for about 24 hours when it will then expire requiring
you to log in again. When you get a token by using the login function, the
token will be saved in a json file in your home directory. Do not touch this
file for it is auto-managed by this script. 

positional arguments:
  action      This argument describes what action you want to take.This can be
              one of the following : {setup, login, get, create, destroy,
              update}.
  noun        This argument describes what you want to apply the action to and
              is not required if the action you submitted is 'login' or
              'setup'.Can be one of : {user[s], instance[s], snapshot[s]}
  specifics   You can throw in args that would normally be prompted for, like
              user names of instance names depending on what you are doing

optional arguments:
  -h, --help  show this help message and exit
  --root      This flag will cause the program to look for a different config
              file, one that contains a root token. If you don't have the root
              token, giving this flag will only cause everything to fail.
```