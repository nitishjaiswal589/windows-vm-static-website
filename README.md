# Windows VM & Static Website Hosting

## Overview
This project demonstrates deploying a Windows Server Azure VM, configuring a web server, modifying web content, and hosting a static website.

## Objectives
- Deploy a Windows Server Azure VM.
- Connect to the VM using RDP/Bastion as applicable.
- Install/configure a web server.
- Create or modify an HTML page.
- Host the page on the VM.
- Verify the website through the VM's web service.

## Technologies
- Microsoft Azure
- Windows Server
- Azure VM
- IIS / Web Server
- HTML
- RDP / Bastion

## Workflow
```text
Azure VM
   ↓
Connect to Windows Server
   ↓
Install Web Server
   ↓
Create HTML Page
   ↓
Place Page in Web Root
   ↓
Start Web Service
   ↓
Test Website
```

## Example Static Page
The hosted page can identify the VM, for example:

```html
<h1>Welcome to VM1</h1>
<p>Azure Static Website Demo</p>
```

## Screenshots
Add:
- Windows VM Overview
- RDP/Bastion connection
- Web server installation
- HTML file
- Web server status
- Website in browser

## Result
A static website was successfully hosted on the Windows Azure VM.

## Key Learning Outcomes
- Windows VM administration
- Web server configuration
- Static website hosting
- Basic HTML deployment
