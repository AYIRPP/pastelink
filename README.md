# Pastelink

Share text and images with a single link. No login required.

Built with **React + Node.js + MongoDB + AWS (EC2 + S3)**.

---

## Project Structure

```
pastelink/
├── backend/
│   ├── server.js              # Express app entry point
│   ├── routes/notes.js        # POST + GET /api/notes
│   ├── .env.example           # Copy to .env and fill in values
│   ├── package.json
│   └── uploads/               # Temp folder (auto-cleaned after S3 upload)
├── frontend/
│   ├── src/
│   │   ├── main.jsx           # React entry + router
│   │   ├── App.jsx            # Create note page
│   │   ├── App.module.css
│   │   ├── ViewNote.jsx       # View shared note page
│   │   ├── ViewNote.module.css
│   │   └── index.css          # Global styles
│   ├── index.html
│   ├── vite.config.js         # Dev proxy: /api → localhost:4000
│   └── package.json
└── deploy/
    ├── deploy.sh              # Full EC2 setup (run once on fresh server)
    ├── setup-aws.sh           # S3 bucket + IAM role (run from local machine)
    ├── setup-https.sh         # Certbot SSL (run after deploy.sh)
    ├── nginx.conf             # Nginx site config
    ├── ecosystem.config.cjs   # PM2 process config
    ├── s3-bucket-policy.json  # Reference: S3 bucket policy
    └── ec2-iam-policy.json    # Reference: IAM policy for EC2 role
```

---

## Quick Start — Local Development

```bash
# 1. Backend
cd backend
npm install
cp .env.example .env
# Edit .env: set S3_BUCKET, AWS_REGION
# For local dev, set AWS credentials in .env or via aws configure
node server.js

# 2. Frontend (separate terminal)
cd frontend
npm install
npm run dev
# Opens at http://localhost:3000
# API calls proxy to http://localhost:4000 automatically
```

---

## Deployment to AWS EC2

### Step 1 — Launch EC2

1. AWS Console → EC2 → **Launch Instance**
2. Name: `pastelink`
3. AMI: **Ubuntu Server 22.04 LTS** (free tier eligible)
4. Instance type: **t3.micro** (free tier: 750 hrs/month for 12 months)
5. Key pair: Create new → download `.pem` file → keep it safe
6. Security Group — allow inbound:
   - SSH (22) — from your IP only
   - HTTP (80) — from anywhere
   - HTTPS (443) — from anywhere
7. Storage: 20GB gp3 (default)
8. Launch!

### Step 2 — Elastic IP (fixed IP)

1. EC2 → Elastic IPs → **Allocate Elastic IP address**
2. **Associate** it with your new instance
3. Note the IP address — this is your server's permanent address

### Step 3 — S3 + IAM (run from your local machine)

```bash
# Install AWS CLI if needed: https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.html
aws configure   # enter your AWS access key + secret

# Run the setup script (replace bucket name — must be globally unique)
chmod +x deploy/setup-aws.sh
./deploy/setup-aws.sh pastelink-images-yourname ap-south-1
```

Then follow the printed instructions to attach the IAM role to your EC2 instance.

### Step 4 — Deploy to EC2

```bash
# Copy project to EC2
scp -i your-key.pem -r . ubuntu@YOUR_ELASTIC_IP:/home/ubuntu/pastelink

# SSH in
ssh -i your-key.pem ubuntu@YOUR_ELASTIC_IP

# Edit nginx.conf: replace YOUR_DOMAIN with your Elastic IP (or domain)
nano /home/ubuntu/pastelink/deploy/nginx.conf

# Run the deploy script
chmod +x /home/ubuntu/pastelink/deploy/deploy.sh
cd /home/ubuntu/pastelink/deploy && ./deploy.sh

# Edit .env with your actual values
nano /home/ubuntu/pastelink/backend/.env
# Set: S3_BUCKET=pastelink-images-yourname

# Restart backend
pm2 restart pastelink-api
```

Your app is now live at `http://YOUR_ELASTIC_IP`

### Step 5 — HTTPS (optional but recommended)

Point a domain name to your Elastic IP (via your domain registrar's DNS settings), then:

```bash
chmod +x /home/ubuntu/pastelink/deploy/setup-https.sh
./setup-https.sh yourdomain.com your@email.com
```

---

## PM2 Cheat Sheet

```bash
pm2 status                    # view all running apps
pm2 logs pastelink-api        # tail live logs
pm2 logs pastelink-api --lines 100  # last 100 lines
pm2 restart pastelink-api     # restart after code changes
pm2 stop pastelink-api        # stop the app
pm2 monit                     # live dashboard (CPU, memory)
```

---

## Useful Commands on EC2

```bash
# Check Nginx status / logs
sudo systemctl status nginx
sudo tail -f /var/log/nginx/error.log

# Check MongoDB
sudo systemctl status mongod
mongosh pastelink --eval "db.notes.countDocuments()"

# Rebuild and redeploy frontend after changes
cd /home/ubuntu/pastelink/frontend
npm run build
sudo cp -r dist/* /var/www/pastelink/

# Restart everything
pm2 restart pastelink-api
sudo systemctl reload nginx
```

---

## Architecture

```
Browser
  │  HTTP/HTTPS
  ▼
Nginx (port 80/443)
  ├── /api/*  → Express API (port 4000, managed by PM2)
  │               ├── POST /api/notes  → saves text to MongoDB, uploads images to S3
  │               └── GET  /api/notes/:id → fetches from MongoDB (includes S3 URLs)
  └── /*      → React static files (/var/www/pastelink)

S3 Bucket
  └── notes/{id}/{filename}  → public read, served directly to browser
```

---

## Cost Estimate (ap-south-1, Mumbai)

| Resource | Free Tier | After Free Tier |
|---|---|---|
| EC2 t3.micro | 750 hrs/month × 12 months | ~$8/month |
| S3 storage | 5GB | $0.023/GB/month |
| S3 requests | 20,000 PUT/month | ~$0.005/1000 |
| Data transfer out | 1GB/month | $0.109/GB |
| Elastic IP | Free (while attached) | Free |

**Estimated total: ~$0–$10/month** depending on usage.

---

## Environment Variables

| Variable | Description | Example |
|---|---|---|
| `NODE_ENV` | Environment | `production` |
| `PORT` | Express port | `4000` |
| `MONGO_URI` | MongoDB connection string | `mongodb://localhost:27017/pastelink` |
| `AWS_REGION` | S3 bucket region | `ap-south-1` |
| `S3_BUCKET` | S3 bucket name | `pastelink-images-yourname` |
| `FRONTEND_ORIGIN` | Allowed CORS origin | `https://yourdomain.com` |
