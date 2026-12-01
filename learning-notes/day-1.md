# Day 1 — AWS EC2 Setup

## Objective

Launch a Linux virtual server on AWS to host a static website.

## Concepts

### Amazon EC2
EC2 provides virtual servers in AWS. I launched an instance to act as my web server.

### AMI
An Amazon Machine Image provides the operating system and configuration used to launch an EC2 instance.

### Instance Type
The instance type determines the virtual server's CPU, memory, and networking capacity.

### Key Pair
The key pair is used for secure SSH authentication. The private key is stored securely on my Windows computer.

### Security Group
A Security Group acts as a virtual firewall.

I configured:
- SSH (TCP 22) from my IP address
- HTTP (TCP 80) from anywhere

### Public IP
The public IP address allows the server to be reached over the internet when the networking and firewall configuration permit it.

## Implementation

- AWS Region: Mumbai
- Region code: ap-south-1
- Operating system: Amazon Linux 2023
- Instance name: devops-portfolio-web-01
- Security group: devops-portfolio-sg

## Verification

- Instance state:
- Status checks:
- Public IP assigned:

## Security

- SSH restricted to my IP address
- Private key stored securely
- Private key not committed to GitHub

## Cost

- Reviewed instance type eligibility
- Reviewed storage configuration
- Reviewed account Free Tier or credit status

## Learning Reflection

Explain in my own words how EC2 provides a virtual server and how networking and Security Groups control access to it.


## Nginx — Web Server Installation and Configuration

### What is Nginx?

Nginx is a web server used to serve static websites and handle HTTP requests from clients.

In this project, Nginx will run on our Amazon Linux EC2 instance and serve our portfolio website to users through a web browser.

### Why do we need Nginx?

Simply storing HTML and CSS files on an EC2 instance does not automatically make them accessible through a browser.

We need a web server to:
- Receive HTTP requests from clients.
- Process requests for website resources.
- Serve HTML, CSS, JavaScript, and other static files.
- Return responses to the browser.

### How Nginx works in our project

1. A user enters the EC2 public IP address in a browser.
2. The browser sends an HTTP request on port 80.
3. The AWS Security Group allows the HTTP request.
4. The request reaches the EC2 Linux server.
5. Nginx receives and processes the request.
6. Nginx returns the requested website content to the browser.

### Installing Nginx

Amazon Linux 2023 uses DNF as its package manager.

Installation command:

```bash
sudo dnf install nginx -y
```

Explanation:
- `sudo`: Executes the command with administrator privileges.
- `dnf`: Package manager used in Amazon Linux 2023.
- `install`: Installs a software package.
- `nginx`: Name of the web server package.
- `-y`: Automatically confirms installation prompts.

### Starting the Nginx service

```bash
sudo systemctl start nginx
```

Starts the Nginx service immediately.

### Enabling Nginx at system startup

```bash
sudo systemctl enable nginx
```

Configures Nginx to start automatically whenever the Linux server boots.

### Checking Nginx service status

```bash
sudo systemctl status nginx
```

Expected status:

```text
Active: active (running)
```

This confirms that the Nginx service is running.

### Testing Nginx locally

```bash
curl http://localhost
```

This sends an HTTP request to the local machine and displays the response returned by Nginx.

`localhost` refers to the current machine itself.

### AWS Security Group Configuration

To make the Nginx web server accessible publicly, HTTP traffic must be allowed.

Configured inbound rule:

| Type | Protocol | Port | Source |
|---|---|---|---|
| HTTP | TCP | 80 | 0.0.0.0/0 |

Port 80 is the default port for HTTP traffic.

### Important Linux commands learned

| Command | Purpose |
|---|---|
| `sudo` | Execute commands with elevated privileges |
| `dnf install` | Install software packages |
| `systemctl start` | Start a service |
| `systemctl enable` | Enable automatic startup |
| `systemctl status` | Check service status |
| `curl` | Send HTTP requests and inspect responses |

### Learning Reflection

I learned that Nginx acts as the web server between the client and the website files stored on the EC2 instance.

The browser communicates with Nginx using HTTP requests. Nginx processes those requests and sends the appropriate website content back to the browser.

I also understood the difference between installing a service, starting it, and enabling it at system startup.

This helped me understand how a Linux server can host a website and make it accessible over the internet.

## Next Steps

- Verify Nginx is running.
- Access the default Nginx welcome page using the EC2 public IP.
- Understand the Nginx document root.
- Replace the default Nginx page with my own portfolio website.

