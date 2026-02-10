# Automated Web Server Provisioning with Vagrant & CentOS 9

## 🚀 Project Overview
This project demonstrates **Infrastructure as Code (IaC)** by automating the deployment of a Linux-based Apache (httpd) web server. Using **Vagrant** and **Shell Scripting**, the entire environment—including the OS installation, network configuration, and website deployment—is handled automatically with a single command.

The website deployed is the **"Big City"** professional HTML/CSS template.

## 🛠 Tech Stack
*   **Virtualization:** Oracle VirtualBox
*   **Infrastructure Tool:** Vagrant
*   **Operating System:** CentOS Stream 9
*   **Web Server:** Apache (httpd)
*   **Scripting:** Bash/Shell

## ⚙️ Automation Workflow (Vagrantfile Logic)
1.  **Provisioning:** Pulls the `centos-stream-9` box.
2.  **Networking:** Assigns a static private IP (`192.168.56.33`) and a bridged public network.
3.  **Optimization:** Allocates 1024MB RAM via the VirtualBox provider.
4.  **Shell Provisioning:** 
    *   Installs `httpd`, `wget`, and `unzip`.
    *   Starts and enables the Apache service.
    *   Downloads the **Big City** template from Tooplate.
    *   Unpacks and deploys the web assets to `/var/www/html/`.
    *   Restarts the service to go live.

## 🏁 How to Run
1. Clone this repository.
2. Ensure you have Vagrant and VirtualBox installed.
3. Open your terminal in the project folder and run:
   ```bash
   vagrant up

   Once the process finishes, access the site at: http://192.168.56.33


   ## 📸 Project Gallery

### Home Page
![Big City Home Page](screenshots/home.png)

### Contact Section
![Contact Us](screenshots/contact.png)

### Gallery Section
![Site Gallery](screenshots/gallery.png)

### Contact Us Section
![Site Gallery](screenshots/contact-us.png)



<h3 align="center">Project Screenshots</h3>

<!-- Home Page -->
<p align="center">
  <img src="screenshots/home.png" width="80%" alt="Home Page">
  <br>
  <i>Figure 1: Automated Deployment - Home Page (Big City Template)</i>
</p>

<!-- About Page -->
<p align="center">
  <img src="screenshots/about.png" width="80%" alt="About Page">
  <br>
  <i>Figure 2: About Section - Information Architecture</i>
</p>

<!-- Gallery Page -->
<p align="center">
  <img src="screenshots/gallery.png" width="80%" alt="Gallery Page">
  <br>
  <i>Figure 3: Gallery Section - Visual Asset Deployment</i>
</p>

<!-- Contact Page -->
<p align="center">
  <img src="screenshots/contact-us.png" width="80%" alt="Contact Page">
  <br>
  <i>Figure 4: Contact Us - Form UI and Footer Integration</i>
</p>