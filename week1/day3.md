# Day 3 Learning 

## Oracle Virtualbox Learning
1. Run the virtual machine with ubuntu installed previously in day two.
2. We can know logs for error, and change network settings.
3. In settings, we can attach a virtual disk image if we did not created a virtual disk image while creating virtual machine.
4. We can even share folders, and can have a different IP for a VM using bridged adapter.
5. We can take a snapshot (copy of vm configuration) to restore to that state at that time. This helps in helping us to restore to that part.

### Start the Machine and check the state of ssh service for remote connection

![vm_installation](Images/day1_vm_installation.png)

1. Login to the machine, and run the command to show the ip.

```
ip addr show
```

![ip_addr_show](Images/day2_ip_addr_show.png)

2. To know the ip of our own local machine in windows in powershell in terminal.

```
ipconfig
```

![local_machine_ip](Images/day2_ip_2.png)

3. Change the network settings in vm to bridged adapter for contacting with vm.

![bridged_adapter](Images/day2_bridged.png)

4. Check ip of the ubuntu vm server.

```
ip addr show
```
![show_ip_addr](Images/day3_show_ip_addr.png)

5. Check if the ip is different, and then check if openssh is installed and is running on vm?

```
# to know the status of the service
sudo systemctl status ssh

# to start the service
sudo systemctl start ssh

# to enable the service on boot
sudo systemctl enable ssh
```

![status_of_the_service](Images/day3_systemctl_status_ssh.png)

6. To install the you could use command, i already have installed, so i did not have to use it.

```
sudo apt update
sudo apt install openssh-server -y
```

### Remote connection from local machine to vm using ssh

1. Check the ip of vm from virtualbox using command. Mine was 192.161.18.121

```
ip addr show
```

2. Go to terminal in windows or host os and run the command with your vm ip.

```
ssh ubuntu@192.168.18.121
```

![ssh_ubuntu](Images/day3_ssh_ubuntu.png)

3. now run, the `ip addr show` in remote terminal we connected through ssh.

![showing_ip_address](Images/day3_showing_ip.png)

4. Show the status of `ssh` service installed `sudo systemctl status ssh`. Press `q` to exit.

![open_ssh_service](Images/day3_open_ssh_service.png)

## Linux Fundamentals
