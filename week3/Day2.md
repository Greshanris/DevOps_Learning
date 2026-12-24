# Week 3 Day 2 Learning

## Vagrant and Services

Last time while setting up vm, we configured many things such as
1. Downloading Virtualbox
2. Downloading ISO image.
3. Setting up, Service, Network, Storage, CPU and such.

All these things are too much time consuming. Now, we are not creating VM through Virtualbox UI, but through Vagrant by defining configuration.

### What is Vagrant?
1. HashiCorp has developed so many configuration and automation tools and one of them is Vagrant.
2. **Vagrant** is the command line utility for managing the lifecycle of virtual machines.
3. Isolate dependencies and their configuration within a single disposable and consistent environment.
4. It supports different virtualization providers such as VirtualBox, VMware, and Hyper-V.

So, Vagrant allows us to define how a virtual machine should be configured instead of 

### VM Management problems
- while managing virutal machines manually, will introduce several problems:
  - **OS Installation** : Installing an operating system repeatedly takes time.
  - **Configuration** : CPU, RAM, Storage and networking must be configured manually.
  - **Consistency** : Different configurations can result in different environments.
  - **Reusability** : Recreating an indentical VM is difficult.
  - **Portability** : Sharing an indentical VM setup with other developers is challenging.
  - **Dependency Management** : Application may require different OS packages, and configurations.

### Vagrant for VM Management
- Vagrant simplifies VM Management through preconfigured images called boxes.
- No OS Installations
- VM Setup through Images (vagrant boxes)
- Images/Boxes available in Vagrant cloud
- Manage VM's with a file (Vagrantfile)
- VM changes automatic through Vagrantfile
- Vagrant commands to manage VM's
- Provision VM/Executing commands and scripts

#### What are Vagrant Boxes?
1. A **Vagrant Box** is a **resuable base image** containing an **operating system** and the **necessary initial configuration for creating virtual machines**.
2. Instead of installing an OS from an ISO file, Vagrant downloads and uses an existing box.
3. For instance,
   1. `ubuntu/jammy64` - Ubuntu 22.04
   2. `ubuntu/noble64` - Ubuntu 24.04
   3. `generic/debian12` - Debian 12

**Advantages**:

- No need to manually install an OS from an ISO.
- VM Setup through reusable images.
- Automated VM provisioning.
- Consistent environments.
- Easy sharing of configurations.
- Easy creation and deletion of VMs.

**Note:** The underlying VM still requires a hypervisor such as VirtualBox. Vagrant automates its management; it does not replace the hypervisor.

### Vagrant Architecture

![day2_0](Images/day2_0.png)

![day2_0_1](Images/day2_0_1.png)

The architecture consists of the following components:
1. **Vagrant CLI** : Command line interface used to manage virtual machines.
2. **Vagrantfile** : Configuration file that defines VM requirements.
3. **Box** : Base operating system image used to create the VM.
4. **Provider** : Software responsible for running the VM, such as VirtualBox.
5. **Provisioner** : Automates software installation, and system configuration inside the VM.
6. **Guest Machine** : The actual virtual machine running the operating system.

### Vagrant work flow

**User** -> **Vagrant CLI** -> **Vagrantfile** -> **Vagrant Core** -> **Provider (VirtualBox)** -> **Virtual Machine** -> **Provisioner** -> **Configured Environment**

### Vagrant Setup

#### Vagrant Installation 

1. Go to this site, [Vagrant Installation](https://developer.hashicorp.com/vagrant/docs/installation) and follow the steps there and download msi file.

```
# For disabling Hyper-V in Windows 11.
bcdedit /set hypervisorlaunchtype off
```

![day2_1](Images/day2_1.png)

2. Then run command `vagrant` it will show common commands.

![day2_2](Images/day2_2.png)

3. `vagrant init` for initialization of vagrant and generate a generic vagrant template file in the same  directory.

![day2_3](Images/day2_3.png)

![day2_4](Images/day2_4.png)

4. We can check it using `ls`.

![day2_5](Images/day2_5.png)

5. To check content we can use `notepad .\Vagrantfile`. We will use code editor instead. The vagrant file is written in ruby programming language, but we do not need to understand each part.

![day2_6](Images/day2_6.png)

6. Most of the contents are commented out.
7. You can check out boxes in this site [https://portal.cloud.hashicorp.com/vagrant/discover](https://portal.cloud.hashicorp.com/vagrant/discover)

![day2_7](Images/day2_7.png)

8.  We can define configuration by uncommenting and putting box name such as `config.vm.box` and `version name`

![day2_8](Images/day2_8.png)

9.  We can download preconfigured vagrantfile using `vagrant init box_name`. Here, `vagrant init bento/ubuntu-26.04`.
10. we can now `vagrant up`
    1.  Bringing machine 'default' up with 'virtualbox' provider.

11. `vagrant up` command will start the machine. If it is not there it will download the box from vagrant cloud, that is defined in vagrantfile and run the machine.
12. `vagrant ssh` will help us in remoting to this machine. For that, vagrantfile should be in current directory.

#### For Vagrant Setup
- We need VT (Virtualization Technology) enabled in BIOS.
- Vagrant tool should be installed such as virtualbox, hypervisor or vmware.

### Vagrant commands
- **vagrant up** -> to start vm
- **vagrant ssh** -> to login vm
- **vagrant halt** -> to poweroff vm
- **vagrant reload** -> to reload/reboot vm
- **vagrant destroy** -> to delete vm
- **vagrant global-status** -> to see the status of all the VMs. It also shows some stale information.

### Now, Let's setup Vagrant unlike previously

1. Vagrant command syntax is like this:
```
vagrant [options] <command> [<args>]
```

2. Create an empty folder and `vagrant init`.
```
mkdir myproject
cd myproject
vagrant init
ls -lrt
```

![day2_9](Images/day2_9.png)

![day2_10](Images/day2_10.png)

3. Open it in notepad or visual studio code `code ./Vagrantfile`

![day2_11](Images/day2_11.png)

4. There are multiple configuration, but noting some are:
   1. `Vagrant.configure("2")` => `2` here is the configuration file's version
   2. `config` is class-object in ruby. For instance, `config.object.---`
   3. `config.vm.box = "bento/ubuntu-26.04"` => box image name
   4. `config.vm.box_version = "202606.01.0"` => box version name
   5. we can customize the vm provider name using
```
  config.vm.provider "virtualbox" do |vb|
    # Display the VirtualBox GUI when booting the machine
    vb.gui = true
  
    # Customize the amount of memory on the VM:
    vb.memory = "1024"

    # Use VirtualBox's Linux-compatible graphics controller for better performance and compatibility with Linux guests
    vb.customize ["modifyvm", :id, "--graphicscontroller", "vmsvga"]
  end
```

![day2_12](Images/day2_12.png)

6. We can port forward using `config.vm.network "forwarded_port", guest: 80, host: 8080` 
7. we can port forwared to specific ip by just adding `config.vm.network "forwarded_port", guest: 80, host: 8080, host_ip: "127.0.0.1"`
8. we can give host only access to machine in a specific ip.
9. We can create a public network, which is generally matched to bridged network.
10. We can sync folder and can provision as well. Let's leave it later.

Now, let's do `vagrant up`:

![day2_13](Images/day2_13.png)

11. For locally login, they use **key based authentication**.
12. Since, `vagrant.vm.boot_timeout` became the problem for booting, we increased it to `600`.
13. Then, we used `vagrant reload` to reload with new vagrant configuration file.
14. And, then, we will now login using **key based authentication** and remote into it using `vagrant ssh`.
15. Another problem arised, regarding the black screen and unable to do `vagrant ssh` so, we found out the timing was issue here. We needed to wait a little more time. But, to see that we even went to make the `vb.gui=true` but it failed. Turned out we needed to use `vb.customize ["modifyvm], :id, "--graphicscontroller", "vmsvga"]` to modify from using default `VBoxSVGA` graphics controller. From there, we found it takes time for booting up everything.
```
 config.vm.provider "virtualbox" do |vb|
    # Display the VirtualBox GUI when booting the machine
    vb.gui = true
  
    # Customize the amount of memory on the VM:
    vb.memory = "1024"

    # Use VirtualBox's Linux-compatible graphics controller for better performance and compatibility with Linux guests
    vb.customize ["modifyvm", :id, "--graphicscontroller", "vmsvga"]
  end
```

16. `vagrant up`

![day2_14](Images/day2_14.png)

17. `vagrant ssh` : key-based authentication

![day2_15](Images/day2_15.png)

18. `vagrant halt` shutdown the machine.

![day2_16](Images/day2_16.png)