# 🚀 Deployment Guide

## Pre-Deployment
- Ensure `.env` file is set correctly
- Production MongoDB URI configured
- EC2 server is up and reachable
- Domain + SSL certificate setup

## Deploy Steps
1. SSH into server
2. Pull latest code: `git pull origin main`
3. Install dependencies: `npm install`
4. Run build (if applicable): `npm run build`
5. Start server: `pm2 restart app`

## CI/CD
- GitHub Actions handles testing + deployment
- Auto PRs for dependency updates