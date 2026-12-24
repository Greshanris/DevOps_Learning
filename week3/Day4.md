# Week 3 Day 4 Learning

## Vagrant learning

1. Previously, we made host-only network, which gives same ip to host as well as virtual machine which we defined earlier in Day 3.md of Week3.
2. We also gave public network (bridged) to the internet.

![day3_0](Images/day3_0.png)

3. `vagrant reload` to reload vagrant file.
4. `vagrant ssh` to ssh into it.
5. We can sync folder as well while also disabling it as well.

![day3_1](Images/day3_1.png)

![day3_1](Images/day3_2.png)

1. Now, the current directory folder is synced with `/vagrant` in the machine.
2. `vagrant reload` reloads vm with changed VagrantConfiguration.

![day3_5](Images/day3_5.png)

* `vagrant ssh`
* If we provision machine with some script like.

![day3_7](Images/day3_7.png)

```
sudo apt update
sudo apt upgrade -y
sudo apt install 
```

Then, we should run \`vagrant reload —provision`

![day3_6](Images/day3_6.png)

## Multi-VM Vagrant file

​

# Web Server

A web server is software (running on a networked  computer) that listens for HTTP/HTTPS request from browsers or other clients and sends back web pages, files, ore error responses.

1. Install `apache2` in the vm through provisioning.

![day3_8](Images/day3_8.png)

## Application Server vs Web Server

So, as per Geeks for Geeks (2025) defines in [website](https://www.geeksforgeeks.org/computer-networks/difference-between-web-server-and-application-server/), A server is a central repository where information and computer programs are held and accessed by the programmer within the network. 

**Web Servers** and **Application Servers** are kind of servers employed to deliver sites and therefore the latter deals with application operations performed between users and back-end business applications of the organization.

### Web Server
A web server is a computer program or device that serves web content, primarily hosting websites and handling HTTP requests from clients (usually web browsers). It accepts requests requests for data and sends the specified documents, primarily static content such as HTML, CSS and images.

For instance,
- Apache HTTP Server
- Nginx
- Microsoft IIS
- Resin

### Application Server

An Application Server a environment for runnign enterprise application. It includes both a web container, and EJB (Enterprise JavaBeans) container, which supports a wide range of applications, including dynamic content and complex business operations. Application servers handle not just HTTP, but also other protocols like RMI (Remote Method Invocation) and RPC (Remote Procedure Calls) making them suitable for hosting both the logic and user interface of applications.

For instance,
- WebLogic
- JBoss
- WebSphere
- GlassFish

### Differences?
1. Web server encompasses web container while application server encompasses Web container as well as EJB container.
2. Web server is useful or fitted for **static content** whereas application server is fitted for dynamic content.
3. Web server consumes or utilizes less resources, while application server utilize more resources.
4. Web servers arrange the run environment for web applications. While application servers arrange the run environment for enterprise applications.
5. In web servers, **multithreading** is supported, while application server does not support multithreading.
6. Web server's capacity is lower than application server. while applicatio server's capacity is higher than web server.
7. In Web server, HTML, and HTTP protocols are used, while in application server, GUI as well as HTTP and RPC/RMI protocols are used.
8. Processes that are not resource-intensive are supported in web server, while processes that are resource-intensive are supported in application server.
9. Transactions and connection pooling is not supported, while transactions and connection pooling is supported.
10. The capacity of fault tolerance is low as compared to application servers while it has high fault tolerance.
11. Web server examples are Apache HTTP Server, Nginx, while Application servers example are JBoss, Glassfish.
​

## Apache2

1. If we install Apach2 using `sudo apt install apache2` and start the service `systemctl start apache2`
2. `ls /etc/apache2`  lists the contents of Apache's main configuration directory on **Debian/Ubuntu Systems.**
   1. **\`**
   1. **`apache2.conf`&#x20;**&#x69;s primary server-side configuration file.
   2. `ports.conf` defines which TCP ports Apache listens on (80, 443).
   3. `site-available/` virtual host definitions and their active symlinks.
   4. `mods-available/mods-enabled` module configs and their active symlinks
   5. `conf-available/conf-enabled` optional config snippets and their active symlinks

![day3_10](Images/day3_10.png)

3. `curl localhost:80` sends gets request to the  localost getting whatever HTTP response it gets such as status line, response headers, and a response body.

![day3_9](Images/day3_9.png)

*
* All this because we made changes to the `/var/www/html/index.html`&#x20;
* **Apache2** renders applications by receiving HTTP requests, fetching requested content from disk or passing it to an interpreter, and sending the response back for the browser to display.
* Apache2 checks whether the URL maps to a static file in the configured `/var/www/html` root.
* For static files (HTML, CSS, JS, images), it serves them directly from disk with appropriate MIME-type headers.
* For **dynamic files** (e.g. PHP), it passes the request to a module like `mod_php`, which executes the script and returns generated HTML.

## Nginx Web Server

Nginx is a **high-performance**, **open-source web server** that can also **function as a reverse proxy**, **load balancer**, and **HTTP cache**.
​
- **Architecture:** Uses an asynchronous, event-driven model with master process, and worker processes, which enable it to handle over 10,000 simultaneous connectoins with very low memory usage which is (2.5 MB per 10k inactive keep-alive connections).