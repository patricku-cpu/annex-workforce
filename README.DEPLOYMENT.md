# Annex Workforce - Production Deployment Guide

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose installed
- Public IP: `98.84.56.161`
- Ports available: 3000, 4000, 5432, 6379, 9200, 9000

### One-Command Deployment

```bash
cd ~/annex-workforce
chmod +x deploy.sh
./deploy.sh
```

This script will:
1. ✅ Validate Docker installation
2. ✅ Build production Docker images
3. ✅ Start all services (PostgreSQL, Redis, Elasticsearch, MinIO, API, Web)
4. ✅ Run database migrations
5. ✅ Seed demo data

---

## 📊 Access URLs

| Service | URL | Purpose |
|---------|-----|----------|
| **Web App** | http://98.84.56.161:3000 | Frontend UI |
| **API** | http://98.84.56.161:4000 | REST API |
| **Swagger** | http://98.84.56.161:4000/docs | API Documentation |
| **MailHog** | http://98.84.56.161:8025 | Email Testing |
| **MinIO** | http://98.84.56.161:9001 | S3 Storage |

---

## 🔐 Demo Credentials

| Role | Email | Password |
|------|-------|----------|
| **Admin** | admin@annexworkforce.com | Admin@12345 |
| **Candidate** | candidate@example.com | Pass@1234 |
| **Employer** | employer@techstartup.io | Pass@1234 |

---

## 📝 Manual Deployment Steps

If you prefer to deploy manually:

### 1. Build Images
```bash
docker-compose -f docker-compose.prod.yml build
```

### 2. Start Services
```bash
docker-compose -f docker-compose.prod.yml up -d
```

### 3. Wait for Services
```bash
sleep 15
```

### 4. Run Migrations
```bash
docker-compose -f docker-compose.prod.yml exec api npx prisma migrate deploy
```

### 5. Seed Data
```bash
docker-compose -f docker-compose.prod.yml exec api npx ts-node prisma/seed.ts
```

---

## 🛠️ Managing Services

### View Logs
```bash
# All services
docker-compose -f docker-compose.prod.yml logs -f

# Specific service
docker-compose -f docker-compose.prod.yml logs -f api
docker-compose -f docker-compose.prod.yml logs -f web
```

### Stop Services
```bash
docker-compose -f docker-compose.prod.yml down
```

### Stop and Remove Data
```bash
docker-compose -f docker-compose.prod.yml down -v
```

### Restart Services
```bash
docker-compose -f docker-compose.prod.yml restart
```

### Check Service Status
```bash
docker-compose -f docker-compose.prod.yml ps
```

---

## 🔍 Verify Deployment

### Health Check
```bash
curl http://98.84.56.161:4000/health
```
Expected: `{"status":"ok","info":{"database":{"status":"up"}}}`

### API Login
```bash
curl -X POST http://98.84.56.161:4000/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@annexworkforce.com","password":"Admin@12345"}'
```
Expected: JWT token response

### Jobs Search
```bash
curl http://98.84.56.161:4000/v1/jobs/search
```
Expected: Job listings

---

## 🔄 Update Deployment

To deploy changes:

```bash
# Pull latest code
git pull origin main

# Rebuild images
docker-compose -f docker-compose.prod.yml build --no-cache

# Restart services
docker-compose -f docker-compose.prod.yml down
docker-compose -f docker-compose.prod.yml up -d

# Run migrations if schema changed
docker-compose -f docker-compose.prod.yml exec api npx prisma migrate deploy
```

---

## 📊 Environment Variables

Edit `.env.production` to customize:

```env
# API
ALLOWED_ORIGINS=http://98.84.56.161:3000,http://localhost:3000
NEXT_PUBLIC_API_URL=http://98.84.56.161:4000

# JWT (generate new for production)
JWT_SECRET=your-new-secret-here
JWT_REFRESH_SECRET=your-new-refresh-secret-here

# Third-party services
SENDGRID_API_KEY=your-sendgrid-key
TWILIO_ACCOUNT_SID=your-twilio-sid
```

---

## 🚨 Troubleshooting

### Port Already in Use
```bash
# Find what's using the port
lsof -i :3000
lsof -i :4000

# Kill the process
kill -9 <PID>
```

### Database Connection Failed
```bash
# Check PostgreSQL health
docker-compose -f docker-compose.prod.yml exec postgres pg_isready -U annex

# View logs
docker-compose -f docker-compose.prod.yml logs postgres
```

### Redis Connection Failed
```bash
# Check Redis health
docker-compose -f docker-compose.prod.yml exec redis redis-cli -a redispass ping
```

### Elasticsearch Not Working
```bash
# Check Elasticsearch status
curl http://98.84.56.161:9200/_cluster/health

# View logs
docker-compose -f docker-compose.prod.yml logs elasticsearch
```

---

## 📈 Performance Tuning

### Database
- Connection pool: `max_connections=100` in PostgreSQL
- Index frequently queried fields

### Redis
- `maxmemory 512mb` for production
- Use `allkeys-lru` eviction policy

### Elasticsearch
- Heap size: `-Xms1g -Xmx1g` for production
- Consider multi-node cluster for high load

### Node.js
- Enable cluster mode for scaling
- Use PM2 for process management

---

## 🔐 Security Checklist

- [ ] Change all default passwords
- [ ] Generate new JWT secrets
- [ ] Enable HTTPS/SSL (via Nginx reverse proxy)
- [ ] Restrict database access
- [ ] Enable firewall rules
- [ ] Set up automated backups
- [ ] Configure rate limiting
- [ ] Enable CORS for production domain only

---

## 📞 Support

For issues or questions:
1. Check application logs: `docker-compose -f docker-compose.prod.yml logs`
2. Verify all services are healthy: `docker-compose -f docker-compose.prod.yml ps`
3. Test health endpoints
4. Review environment configuration

---

## 🎯 Next Steps

1. **SSL/TLS** - Set up Nginx reverse proxy with Let's Encrypt
2. **Monitoring** - Add Prometheus & Grafana
3. **Backup** - Configure automated PostgreSQL backups
4. **CI/CD** - Set up GitHub Actions for auto-deployment
5. **Scaling** - Use Kubernetes for multi-instance deployments
