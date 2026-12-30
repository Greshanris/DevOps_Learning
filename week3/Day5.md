# Week 3 Day 5 Learning

## Web Server

### Apache Web server installation

1. To install apache web server, we would:

```
sudo apt update && sudo apt install apache2
```

2. To know if the service is running or not, we will check: I did it through Vagrant provisioning. so i will only run `systemctl status apache2`.
```
sudo systemctl status apache2
```

![day4_1](Images/day4_1.png)

![day4_2](Images/day4_2.png)


3. To know the logs of the system we will check `ls /var/log/`

![day4_3](Images/day4_3.png)

4. To know the apache2's access log, we can do `cat /var/log/apache2/access.log`, or we could know error log, we can do `cat /var/log/apache2/error.log`.

![day4_4](Images/day4_4.png)

5. For any service's log files, it is same `cat /var/log/service_name/*.log`
6. HTTP uses port `80`, DNS uses port `53` (TCP and UDP), and SSH uses port `22`.
7. `curl http://localhost:80` where localhost is `127.0.0.1` gives html content when get request is passed.

![day4_5](Images/day4_5.png)

On local machine's browser, public ip of vm, port 80 we could access the deployed default html content. `http://192.168.18.124:80`, or we can access private ip we banded together using `http://192.168.54.2` which as defined in vagrant file.

![day4_6](Images/day4_6.png)

8. `journalctl -u apache2` gives full logs given during `sudo systemctl status apache2`

![day4_7](Images/day4_7.png)

### Apache2 configuration layout

![day4_0](Images/day4_0.png)

![day4_8](Images/day4_8.png)


- This is the configuration layout file. `ls /etc/apache2/`

![day4_9](Images/day4_9.png)

- `apache2.conf` is the mainconfiguration file. It puts the pieces together by including all remaining configuration files when starting up the web server.

![day4_10](Images/day4_10.png)

- `ports.conf` is always included from the main configuration file. It is used to determine the listening ports for incoming connections, and this file can be customized anytime.
- Configuration files in the `mods-enabled/`, `conf-enabled/` and `sites-enabled/` directories contain particular configuration snippets which manage modules, global configuration fragments, or virtual host configurations, respectively.
- They are activated by symlink available configuration files from their respective `*available` counterparts. These should be managed by using our helpers `a2enmod`, `a2dismod`, `a2ensite`, `a2dissite`, and `a2enconf`, `a2disconf`.
- The binary is called apache2, and is managed using systemd, so to start/stop the service use `systemctl start apache2` and `systemctl stop apache2`, and use `systemctl status apache2` and `journalctl -u apache2` to check status. `system` and `apache2ctl` can also be used for service management if desired.
- **Calling** `/usr/bin/apache2` directly will not wwork with the default configuratoin

### Apache Configuration files

1. `cd /etc/apache2/` changes directory to `/etc/apache2/`

![day4_11](Images/day4_11.png)

2. We can change default ports and such configuration as per requirement for apache2.

![day4_12](Images/day4_12.png)

#### For HTTPS or SSL

1. `digi-cert`
2. for ssl 90 days there is `[let's encrypt](https://letsencrypt.org/)` certificate is there.

## Wordpress

- Wordpress is a popular free, open-source content management system (CMS) written in **PHP** and paired with a **MySQL/MariaDB** database.
- **Extensibility:**
  - 78,000+ plugins and thousands of themes available.
- **Use Cases:**
  - Blogs, business sites, e-commerce (via WooCommerce), membership sites, forums, and more.

### Research on How DNS works? (Homework)

1. DNS (Domain Name System) is a hierarchical, distributed database that translates, human-readable domain names such as `example.com` to machine-readable IP addresses.
2. It operates primarily over UDP port 53 and TCP for large responses.

#### The hierarchy

1. DNS is structured as an **inverted tree:**
   1. **.com** (top-level domain /TLD)
   2. **example.com** (second-level domain)
   3. **www.example.com** (subdomain)

Each level is managed by **independent** name servers, so no **single** server holds every domain on Earth.

#### Resolution Process

When we type `www.example.com` into a browser:

1. **Browser cache**: The browser checks its own in-memory cache (e.g., Chrome, caches for 60s)
2. **OS cache/hosts file**: The operating system's stub resolver checks its cache and the local hosts file.
3. **Recursive resolver**: On a miss, the query is sent to a **recursive resolver** (your ISP's DNS server, or a public one like Cloudflare DNS 1.1.1.1). The resolver checks its own cache; if still a miss, it begins the iterative walk:
4. **Root name server**: The resolver asks one of the **13 root server clusters** (a-m.root-servers.net, anycast across hundreds of machines). The root does not know the IP, but returns a **referral** to the `.com` TLD nameservers.
5. **TLD name server**: The resolver asks a `.com` TLD Server. It returns another referral: the **authoritative nameservers** for `example.com`.
6. **Authoritative nameserver**: The resolver queries the domain's authoritative server, which holds the actual zone file and returns the final **A record** (IPv4) or **AAAA record** (IPv6).
7. **Cache & Return**: The resolver caches the answer for the record's TTL (Time To Live, in seconds) and returns the IP to your browser, which then opens a TCP connection to that address.
