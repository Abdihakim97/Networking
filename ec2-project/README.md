# AWS EC2 NGINX Web Server with Custom Domain

## Project Overview

This project demonstrates how to deploy a publicly accessible web server using Amazon Web Services (AWS), configure NGINX, and connect a custom domain name using DNS.

The goal is to understand the fundamentals of cloud infrastructure, networking, DNS resolution, Linux administration, and basic web hosting.

Instead of accessing a web server using its public IP address, I configured a custom domain that resolves to an Amazon EC2 instance running NGINX.

This project is part of my journey toward becoming a Cloud / DevOps Engineer.

## Project Objectives

- Purchase and configure a custom domain.
- Launch an Amazon EC2 instance.
- Install and configure the NGINX web server.
- Configure AWS Security Groups to allow HTTP traffic.
- Create a DNS A record pointing the domain to the EC2 public IPv4 address.
- Access the NGINX landing page through the custom domain.

## Technologies and Services Used

| Technology | Purpose |
|---|---|
| AWS EC2 | Hosts the virtual machine running the web server |
| Amazon Linux | Operating system installed on the EC2 instance |
| NGINX | Web server handling incoming HTTP requests |
| Cloudflare | DNS management for the custom domain |
| DNS A Record | Maps the custom domain to the EC2 public IPv4 address |
| AWS Security Groups | Controls inbound and outbound network traffic |
| HTTP | Allows users to access the web server |
| SSH | Provides secure remote access to the EC2 instance |