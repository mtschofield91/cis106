# Final Project Deliverable 2

---

## 1. What are the server hardware specifications (VM machine settings)?

As per the instructions I kept setup basic.
   * Debian 13 No GUI
   * 1 CPU Core
   * 20G Storage
   * 4G RAM
   * Network: Brigded Adapter

<img src="server-hw-settings-1.png" alt="First HW Setting SS" width="350">

<img src="server-hw-settings-2.png" alt="Second HW Settings SS" width="350">

<img src="server-hw-settings-3.png" alt="Third HW Settings SS" width="350">

<img src="server-hw-settings-4.png" alt="Fourth HW Settings SS" width="350">

---

## 2. What is the Debian Login Screen?

<img src="server-login.png" alt="Log in Screen" width="350">

---

## 3. What is the IP Address of your Debian Server Virtual Machine?

 The command used was ```hostname -I```, which displays a machines IP Address.

<img src="server-ipaddress.png" alt="IP Address of Server" width="350">

---

**NOTE: FROM THIS POINT ON I USED SSH TO REMOTELY ACCESS THE SERVER THROUGH A SEPERATE LINUX COMPUTER**

---

## 4. How do you work with the Firewall in Debian?

The firewall utilized here is UFW (Uncomplicated Firewall). It is a simplified program for defining and modifying rulesets to manage the firewall.

### 4a. How do you check if the Firewall is running?

The command used is ```sudo ufw status```. This displays the status of the Firewall, as well as rules set both enabled or disabled.

<img src="q4-1.png" alt="ufw Status" width="350">

### 4b. How do you disable the Firewall?

The command used is ```sudo ufw disable```. I did not want to leave it disabled however so I followed it up with ```sudo ufw enable```, which provided a warning that it may interupt my SSH connection.

<img src="q4-2.png" alt="ufw Disabled" width="350">

### 4c. How do you add Apache to the Firewall?

To add Apache to the Firewall as an approved program, the command used is ```sudo ufw allow Apache```. It added the program to the approved list and I used the ```status``` command to display the new ruleset.

<img src="q4-3.png" alt="Add Apache to Firewall" width="350">

---

## 5. What Different commands do we use to work with Apache?

Apache has its own set of commands that maintain a similiar logic to Linux commands.

### 5a. What is the command you use to check if Apache is running?

The command used to show the Apache server's status is ```sudo systemctl status apache2```. 

<img src="q5-1.png" alt="Apache Status" width="350">

### 5b. What is the command you use to stop Apache?

The command used to stop Apache is ```sudo systemctl stop apache2```. I followed this up with the ```status``` command, and as you can see in the image below, it lists its activity as ```inactive```.

<img src="q5-2.png" alt="Stop Apache" width="350">

### 5c. What is the command you use to restart Apache?

The command used to restart Apache is ```sudo systemctl restart apache2```. I repeated the ```status``` command to demonstrate that the activity is once more set to ```active(running)```.

<img src="q5-3.png" alt="Restart Apache" width="350">

### 5d. What is the command used to test Apache configuration?

The command used to test Apache config is ```sudo apache2ctl configtest```. It gave me back an warning about my domain name, but the important response is ```Syntax OK```. This means that the program scanned, parsed, and returned no sytax errors within its instruction files.

<img src="q5-4.png" alt="Apache Config Test" width="350">

### 5e. What is the command used to check the installed version of Apache?

So this one gave me a bit of trouble. There is a few commands I found, ```apache2 -v```, ```apache2ctl -v```, and utilizing its full path ```/usr/sbin/apache2 -v```. The first two returned an error to me, displaying the command was not found. After looking around I learned that,for whatever reason, my shell environment did not automatically store the ```/usr/sbin/``` as a default location to check within its ```PATH``` variable and therefore needs to be manually pointed at it, hence the full path option.

<img src="q5-5.png" alt="Apache Version" width="350">

### 5f. What are some common configuration files for Apache?

The config files for Apache can be found in ```/etc/apache2/```.

<img src="q5-6.png" alt="Apache Config Files" width="350">

### 5g. Where does Apache store logs?

Apache stores its log files in ```/var/log/apache2/```. Both ```access.log``` and ```error.log``` are relatively common, but the third was a bit of a mystery to me. Upon further investigation I found it is where Virtual Host logs are stored. At first I hypothisised that it was where users remoteing in or "virtual access" stored their logs and actions. Upon further investigation, from what I can gather, Virtual Hosts are a method of hosting multiple websites on one server with its own configurations.

<img src="q5-7.png" alt="Apache Logs" width="350">

### 5h. What are some basic commands we can use to review logs?

The commands that can be used are the same ones you might use to display, search, and organize files in the Linux command-line. Commands such as ```cat```, ```tail```, ```grep```, and ```sort```, to name a few.

<img src="q5-8.png" alt="Log Commands" width="350">

---

