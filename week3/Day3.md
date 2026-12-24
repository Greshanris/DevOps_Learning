# Week 3 Day 3 Learning

## Vagrant Learning

Previously, we learned about introduction, and running up images.

Here, we will learn about further regarding vagrant.

### Vagrantfile

1. The connection between VM and host which is here well be setup using private network, we will uncomment the line `config.vm.network "private_network", ip: "192.168.33.10"` 

![day2_17](Images/day2_17.png)

2. Then, go to virtualbox, network settings, and whatever is the IP, we will change into it.

![day2_18](Images/day2_18.png)

![day2_19](Images/day2_19.png)

3. Now, save it, and remove previous vagrant folder where all previous private_key, sunced_folder, or machine_state, or action_provision, or loader was defined using `rmdir ./.Vagrant` in powershell or `rm -rf ./.vagrant` in terminal.

![day2_20](Images/day2_20.png)

![day2_21](Images/day2_21.png)

4. At first it will check if image is there in cloud, or locally.
5. To know what vagrant boxes are available, we can do: `vagrant box list`

![day2_22](Images/day2_22.png)

6. if we uncomment `config.vm.provider "virtualbox"...` and make `vb.gui = true`, then while booting, a graphical user interface comes up.
7. Now, let's do `vagrant up` now.
   1. its first import base box.
   2. Then, it matches mac address for NAT networking
   3. Then, it checks if box is up to date or not.
   4. Then, it sets the name of the vm.
   5. Then, it clears any previously set network interface.
   6. Then, it prepares network interface based on default configuration such as
      1. Adapter 1: nat
      2. Adapter 2: hostonly
      3. Adapter 3: bridged
   7. Then, it forwards ports based on default configuration since we did not change anything here.
   8. Then, it boots vm, waits fo machine to be booted.
   9. Then, it gives vm ssh address which is basically `127.0.0.1:host_port_defined`
   10. Then, defines username as `vagrant`.
   11. Then, authentication method as private key.
8.  `vagrant ssh` into it.

![day2_23](Images/day2_23.png)

All Day 3 was debugging the booting time and box issue which is already defined in day2 of week3.