# Day 1 – AWS EC2 Setup & Nginx Web Server Configuration

## Objective
Provision a Linux virtual server on AWS using Amazon EC2 and configure Nginx to prepare the environment for hosting a static portfolio website.

## 1. AWS EC2 Instance Setup

Created an Amazon EC2 instance to serve as the hosting environment for my portfolio website.

**Configuration Details**

| Parameter | Configuration |
|---|---|
| AWS Region | Mumbai |
| Region Code | `ap-south-1` |
| Operating System | Amazon Linux 2023 |
| Instance Name | `devops-portfolio-web-01` |
| Security Group | `devops-portfolio-sg` |
| Authentication | SSH Key Pair |

### Key Concepts Learned

- **Amazon EC2:** Provides scalable virtual servers in the AWS cloud.
- **AMI:** Defines the operating system and initial configuration of an EC2 instance.
- **Instance Type:** Determines the CPU, memory, and networking capacity.
- **Key Pair:** Enables secure SSH authentication using a private key.
- **Security Group:** Acts as a virtual firewall controlling inbound and outbound traffic.
- **Public IP:** Allows external users to access the server over the internet when networking and firewall settings permit.

### Security Group Configuration

| Type | Protocol | Port | Source |
|---|---|---|---|
| SSH | TCP | 22 | My Public IP |
| HTTP | TCP | 80 | `0.0.0.0/0` |

**Security Practices Followed**
- Restricted SSH access to my IP address.
- Stored the private key securely on my Windows machine.
- Ensured the private key was not committed to GitHub.
- Reviewed instance type, storage configuration, and AWS Free Tier or account credit eligibility.

## 2. Nginx Installation and Configuration

### What is Nginx?

Nginx is a lightweight, high-performance web server used to handle HTTP requests and serve static website content such as HTML, CSS, and JavaScript.

In this project, Nginx acts as the web server running on the EC2 instance.

### Installation

Updated the server environment and installed Nginx using the DNF package manager.

```bash
sudo dnf install nginx -y
```

### Service Management

Started the Nginx service:

```bash
sudo systemctl start nginx
```

Enabled Nginx to start automatically after system reboot:

```bash
sudo systemctl enable nginx
```

Verified the service status:

```bash
sudo systemctl status nginx
```

**Expected Result:** `Active: active (running)`

### Local Testing

Verified the Nginx web server locally using:

```bash
curl http://localhost
```

This command sends an HTTP request to the local server and displays the response returned by Nginx.

## 3. How Website Requests Work

Understood the request flow between a browser, AWS networking, and the Nginx web server.

1. A user enters the EC2 public IP address in a web browser.
2. The browser sends an HTTP request through port 80.
3. The AWS Security Group allows the incoming HTTP traffic.
4. The request reaches the EC2 Linux instance.
5. Nginx receives and processes the HTTP request.
6. Nginx serves the requested website content to the browser.

## 4. Important Linux Commands Learned

| Command | Purpose |
|---|---|
| `sudo` | Execute commands with elevated privileges |
| `dnf install` | Install software packages |
| `systemctl start` | Start a system service |
| `systemctl enable` | Enable automatic service startup |
| `systemctl status` | Check service status |
| `curl` | Send HTTP requests and inspect responses |

## 5. Learning Outcomes

By completing Day 1, I gained practical experience in:

- Understanding AWS EC2 and cloud-based virtual servers.
- Launching an Amazon Linux 2023 instance.
- Configuring SSH and HTTP access through Security Groups.
- Understanding SSH key-based authentication.
- Connecting Linux server administration with cloud infrastructure.
- Installing and managing Nginx using DNF and systemctl.
- Understanding how HTTP requests reach a web server.
- Testing web server responses using curl.

## 6. Learning Reflection

Today, I learned how to provision a Linux virtual server using AWS EC2 and prepare it for website hosting.

I understood that EC2 provides the computing infrastructure, while Security Groups control network access to the instance. I also learned how Nginx receives HTTP requests and serves website files to users.

Working with Linux commands helped me understand package installation, service management, and basic web server administration.

This hands-on exercise gave me a foundation in AWS infrastructure, Linux administration, and web server configuration.

## 7. Next Steps

- Verify the EC2 instance status checks.
- Access the default Nginx welcome page using the EC2 public IP.
- Explore the Nginx document root (`/usr/share/nginx/html`).
- Replace the default Nginx page with my portfolio website.
- Verify that the website is accessible through a browser.

---

**Day 1 Status:** EC2 infrastructure setup and Nginx configuration – Initial implementation completed.