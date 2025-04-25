# ⚙️ Setup Guide

## Pre-requisites
- Node.js 18.x
- MongoDB (local or Atlas)
- Git
- Docker (optional)
- EC2 / VPS access (for production)

## Installation Steps
```bash
git clone https://github.com/your-username/your-repo.git
cd your-repo
npm install
```

## Environment Configuration
Create a `.env` file with:
```env
PORT=3000
MONGO_URI=mongodb+srv://...
JWT_SECRET=your-secret
```

## Start
```bash
npm run dev
```