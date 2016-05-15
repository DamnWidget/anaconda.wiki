Anaconda can use vagrant boxes environments to lint and complete your code. Some IDE utilities will not work when vagrant environments are in use, for example the Goto IDE command will not work if you try to go to a file that is stored in the vagrant box.

## Vagrant guest machine preparation

In order to use remote python interpreters living on guest vagrant machines with anaconda the user has to prepare the guest environment first following the next steps.

### Add local anaconda installation as shared folder 

Your guest machine needs access to the anaconda code base to run a minified version of the `jsonserver` that is already present in your anaconda installation. To add your local anaconda installation as shared folder just add the configuration below in your `Vagrantfile`
```ruby
{config}.vm.synced_folder '{local_anaconda_installation}', '{mount_point}' 
```
Change `{config}` for the name of the config of your vm box (if your machine is the default machine it will be just `config.vm.synced_folder` but if for example your machine is called `django_project1` it will be `django_project1.vm.synced_folder`).

Change `{local_anaconda_installation}` to the path where anaconda is installed in your system, that will be:
* Linux: `~/.config/sublime-text-3/Packages/Anaconda`
* OS X: `~/Library/Application Support/Sublime Text 3/Packages/Anaconda`
* Windows: `%APPDATA%\\Roaming\\Sublime Text 3\\Packages\\Anaconda`

Change `{mount_point}` to whatever directory inside your guest machine that you want to mount it, for example `/anaconda`

So for example to share the anaconda local installation directory using OS X as host and the default config in `Vagrantfile` and using the vagrant home as mount point you should use something like:
```ruby
config.vm.synced_folder '~/Library/Application Support/Sublime Text 3/Packages/Anaconda' '~/anaconda'
```

### Configure your vagrant_server

Now that you have a fresh copy of the vagrant server you can edit the configuration file to adapt it to your needs (you can configure vagrant support in three different ways, take a look at the next sections to know how to configure network properly).

The vagrant_server configuration file is just a python script that defines the value of four variables:
```python
python_interpreter = "python3"        # the python interpreter to use
project = "MyAmazingProject"          # the name of the project (mainly for logging purposes)
extra_paths = None                    # homologous to regular anaconda extra_paths (they must live in the guest machine)
port = '19360'                        # the port to listen on (must be a string)
```

### Starting the vagrant_server

Now we can just start the server executing with any python interpreter the `server.py` file in the root of the `vagrant_server` branch:

    (vagrant guest machine) $ python server.py

### Configure Sublime Text 3 project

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
                "port": 19360               // guest machine port
            }
        }       
    }
}
```

### Restart your Sublime Text 3

Anaconda can't switch from regular to vagrant so you will need to restart your Sublime Text 3

## Vagrant Network configuration

Vagrant support works only when vagrant network is properly configured, the possible valid configurations are shown below

### Forwarded Port

Forwarded ports allow you to access a port on your host machine and have all data forwarded to a port on the guest machine, over either TCP or UDP. Configure one is as easy as set the right configuration in your `Vagranfile`:

```ruby
config.vm.network :forwarded_port, guest: 19360, host: 1936
```

Then you can configure your anaconda to use this port in your local host to connect to the guest machine jsonserver:

```json
    ...
    "network": {
        "mode": "forwarded",
        "port": 1936
    },
```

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
        "address": "192.168.5.10",
        "port": 19360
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
        "mode": "public",
        "port": 19360,
        "interface": "eth1"   // this optional parameter is used to discover the right IP where to connect with
    },
```

When the vagrant network mode is set as public, anaconda will discover the guest IP address through the `vagrant ssh` command in the local machine.