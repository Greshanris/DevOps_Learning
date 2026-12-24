# Week 3 Day 4 Learning

## Vagrant learning

1. Previously, we made host-only network, which gives same ip to host as well as virtual machine which we defined earlier in Day 3.md of Week3.
2. We also gave public network (bridged) to the internet.

![](blob:vscode-webview://17uio02ji2rhni6ermrbvasevtldcamjrdhis308e05mnpdniup4/4cb751e2-9245-4cc6-ba69-eaa8792e4bdd)

1. `vagrant reload` to reload vagrant file.
2. `vagrant ssh` to ssh into it.
3. We can sync folder as well while also disabling it as well.

![](blob:vscode-webview://17uio02ji2rhni6ermrbvasevtldcamjrdhis308e05mnpdniup4/cf516d87-0462-4108-81f0-4e09efbc280a)
![](blob:vscode-webview://17uio02ji2rhni6ermrbvasevtldcamjrdhis308e05mnpdniup4/0226d75a-f3cc-4b2e-a581-7b1701eb3a73)


6. Now, the current directory folder is synced with `/vagrant` in the machine.
7. `vagrant reload` reloads vm with changed VagrantConfiguration.

![](blob:vscode-webview://17uio02ji2rhni6ermrbvasevtldcamjrdhis308e05mnpdniup4/a43bc054-b289-44b0-af9f-b683c0e2868c)

* `vagrant ssh`
* If we provision machine with some script like&#x20;

![](blob:vscode-webview://17uio02ji2rhni6ermrbvasevtldcamjrdhis308e05mnpdniup4/026da7d4-8a4f-4eb5-95c5-185a9abd1ba0)

```
sudo apt update
sudo apt upgrade -y
sudo apt install 
```

Then, we should run \`vagrant reload —provision

![](blob:vscode-webview://17uio02ji2rhni6ermrbvasevtldcamjrdhis308e05mnpdniup4/a27d799e-886e-43e6-9f8c-90e6eac22890)

## Multi-VM Vagrant file

​

# Web Server

A web server is software (running on a networked  computer) that listens for HTTP/HTTPS request from browsers or other clients and sends back web pages, files, ore error responses.

1. Install `apache2` in the vm through provisioning.

![](blob:vscode-webview://17uio02ji2rhni6ermrbvasevtldcamjrdhis308e05mnpdniup4/4de2978d-10dc-4e9a-9dc3-4f9f7f7c5f2d)

## Application Server vs Web Server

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

`​`

1. `curl localhost:80` sends gets request to the  localost getting whatever HTTP response it gets such as status line, response headers, and a response body.
![](blob:vscode-webview://17uio02ji2rhni6ermrbvasevtldcamjrdhis308e05mnpdniup4/50d9c8b9-534d-4f98-bc57-20f185152cfc)

*
* All this because we made changes to the `/var/www/html/index.html`&#x20;
* **Apache2** renders applications by receiving HTTP requests, fetching requested content from disk or passing it to an interpreter, and sending the response back for the browser to display.
* Apache2 checks whether the URL maps to a static file in the configured `/var/www/html` root.
* For static files (HTML, CSS, JS, images), it serves them directly from disk with appropriate MIME-type headers.
* For **dynamic files** (e.g. PHP), it passes the request to a module like `mod_php`, which executes the script and returns generated HTML.

## Nginx Web Server

​
