Travel Memory – MERN Stack Deployment on AWS

Project Overview

This project demonstrates the deployment of the Travel Memory application (MERN Stack) on AWS EC2 as part of the assignment requirements.

The objective was to:

- Deploy the backend (Node.js + Express)
- Deploy the frontend (React production build)
- Configure reverse proxy using Nginx
- Enable communication between frontend and backend
- Create multiple EC2 instances
- Configure Application Load Balancer and Target Group
- Integrate Cloudflare for public access
- Prepare architecture documentation

------------------------------------------------------------

Architecture Flow

User (Browser)
    |
Cloudflare Tunnel (trycloudflare.com)
    |
AWS Application Load Balancer (HTTP : 80)
    |
Target Group (Port 80 – Health Checks Enabled)
    |
EC2 Instance 1
EC2 Instance 2
EC2 Instance 3
    |
MongoDB Atlas (Cloud Database)

------------------------------------------------------------

Cloud Infrastructure Details

Cloud Provider: AWS
Region: Europe (Stockholm)
Operating System: Ubuntu 22.04 / 24
Web Server: Nginx
Backend Runtime: Node.js 18 LTS
Process Manager: PM2
Database: MongoDB Atlas
Load Balancer: Application Load Balancer
Target Group Protocol: HTTP (Port 80)
Public Access: Cloudflare Tunnel

------------------------------------------------------------

Backend Deployment Steps

1. Cloned the repository from GitHub
2. Navigated to backend directory
3. Installed dependencies using:
   npm install
4. Created .env file with:
   PORT=3000
   MONGO_URI=<MongoDB Atlas URI>
   JWT_SECRET=<secret>
5. Started backend using PM2:
   pm2 start index.js --name travel-backend
   pm2 save
   pm2 startup

Backend was verified on localhost:3000

------------------------------------------------------------

Frontend Deployment Steps

1. Updated API base URL in urls.js
2. Created production build:
   npm run build
3. Copied build files to Nginx directory:
   sudo cp -r build/* /var/www/html/
4. Restarted Nginx

Frontend successfully communicated with backend via reverse proxy.

------------------------------------------------------------

Nginx Reverse Proxy Configuration

- /api routes forwarded to localhost:3000
- / serves React static files
- Removed /api prefix before forwarding

This ensured secure and clean frontend-backend communication.

------------------------------------------------------------

Scaling and Load Balancing

1. Created three EC2 instances
2. Created Target Group (HTTP, Port 80)
3. Enabled health checks
4. Registered EC2 instances in Target Group
5. Created Application Load Balancer
6. Configured Listener (HTTP 80 → Target Group)

Load balancer distributes traffic across instances.

------------------------------------------------------------

Cloudflare Integration

1. Installed cloudflared on EC2
2. Created tunnel using:
   cloudflared tunnel --url http://<load-balancer-dns>
3. Public URL generated using trycloudflare.com
4. Application accessed successfully via Cloudflare URL

------------------------------------------------------------

Security Configuration

- Port 22 (SSH) allowed from specific IP
- Port 80 (HTTP) allowed from 0.0.0.0/0
- Port 443 (HTTPS) allowed
- Backend not exposed directly to public
- Load balancer handles traffic distribution

------------------------------------------------------------

Assignment Requirement 	 Status

Backend Setup: 		Completed
Frontend Setup: 	Completed
Reverse Proxy: 		Completed
EC2 Deployment: 	Completed
Multiple Instances: 	Completed
Target Group: 		Completed
Load Balancer: 		Completed
Cloudflare Integration: Completed
Architecture Diagram: 	Completed
Documentation: 		Completed

------------------------------------------------------------

Conclusion

The Travel Memory application was successfully deployed on AWS EC2 with multiple instances behind an Application Load Balancer. 

Frontend and backend communication was configured using Nginx reverse proxy. 

Cloudflare Tunnel was used to provide secure public access to the application.

This project demonstrates practical understanding of cloud deployment, load balancing, reverse proxy configuration, and scalable architecture design.

------------------------------------------------------------

Author:
Rahul Sahane
Postgraduate Program in Multi Cloud Architecture & DevOps
