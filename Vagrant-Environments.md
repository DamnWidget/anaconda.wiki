Anaconda can use vagrant boxes environments to lint and complete your code. Some IDE utilities will not work when vagrant environments are in use, for example the Goto IDE command will not work if you try to go to a file that is stored in the vagrant box.

Anaconda will copy itself in your guest machine shared folder and execute a python interpreter (it can be a virtualenv) in the guest machine that will run the anaconda jsonserver process.

## Anaconda vagrant configuration

Vagrant environments work only per-project, that means there is no a global anaconda vagrant configuration. Anaconda will try to use always the local python interpreter if not specific project configuration is provided so the user will always provide a valid project configuration file in order to use vagrant support with anaconda.

A vagrant configured anaconda project looks like this
```json
{
    ...
    "settings": {
        "vagrant_environment": {
            "directory": "~/vagrant",       // Directory where the Vagranfile is located in your local machine
            "machine": "Ubuntu-12.0",       // if no machine is provided default is used
            "network": {
                "mode": "private",          // configured vagrant network mode
                "address": "192.168.5.10",  // guest machine IP address
            },
            "python_interpreter": "/home/vagrant/.virtualenvs/MyProject/bin/python",  // on guest machine
            "extra_paths":  // on guest machine
            [
                "/usr/share/openerp"  // on guest machine
            ] 
        }       
    }
}
```

## Vagrant Network configuration

Vagrant support works only when vagrant network is properly configured, the possible valid configurations are shown below

### Forwarded Port

Forwarded ports allow you to access a port on your host machine and have all data forwarded to a port on the guest machine, over either TCP or UDP. Configure one is as easy as set the right configuration in your `Vagranfile`:

```ruby
config.vm.network :forwarded_port, guest: 9090, host: 9999
```

Then you can configure your anaconda to use this port in your local host to connect to the guest machine jsonserver:

```json
    ...
    "network": {
        "mode": "forwarded".
        "port": 9999
    },
```

The only problem with this method is that in case the running jsonserver in the guest machine get stuck or crash without cleaning the resources in a proper way, the reconnection can take longest than with private and public configurations because the anaconda plugin has to wait until the server port get cleaned in the guest machine.

### Private Networks

Private networks allow you to access your guest machine by some address that is not publicly accessible from the global internet. You can configure a private network for your guest machine using setting up the `vm.network` option in your `Vagrantfile`, for example:

```ruby
    config.vm.network "private_network", ip: "192.168.5.10"
```

You have to specify a vagrant netowork configuration in your anaconda configuration, for private networks it should be:
```json
    ...
    "network": {
        "mode": "private",
        "address": "192.168.5.10"
    },
```

### Public Networks

Public networks allow your guest machines to be allocated from others hosts in your local network (or event from the internet). To configure a public network just set the `vm.network` config option in your `Vagrantfile` like:

```ruby
config.vm.network :public_network
```

In this case we don't have to specify the address of our guest machine in the anaconda configuration (mainly because we don't know it):

```json
    ...
    "network": {
        "mode": "public"
    },
```

When the vagrant network mode is set as public, anaconda will discover the guest IP address through the `vagrant ssh` command in the local machine.