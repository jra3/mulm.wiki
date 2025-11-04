# Production Deployment

Complete guide for deploying code changes to the production BASNY BAP application.

## Quick Reference

- **Production URL**: https://bap.basny.org
- **Server IP**: 98.91.62.199 (Elastic IP - eipalloc-01f29c26363e0465a)
- **SSH Access**: `ssh BAP` (configured in ~/.ssh/config)
- **Application Path**: `/opt/basny`
- **Data Path**: `/mnt/basny-data`

## Architecture Overview

```
AWS EC2 Instance (t3.micro)
├── Docker Compose Stack
│   ├── basny-nginx (reverse proxy, ports 80/443)
│   ├── basny-app (Node.js application, port 4200 internal)
│   └── basny-certbot (SSL certificate renewal)
├── EBS Data Volume - vol-0aba5b85a1582b2c0 (8GB at /mnt/basny-data) ⚠️ CRITICAL
│   ├── app/
│   │   ├── config/config.production.json
│   │   └── database/database.db
│   └── nginx/
│       ├── certs/ (SSL certificates)
│       ├── logs/ (access/error logs)
│       └── webroot/ (ACME challenges)
└── Elastic IP: 98.91.62.199 ⚠️ PROTECTED
```

**⚠️ CRITICAL**: See [Infrastructure-Guide](Infrastructure-Guide) for details on protected resources.

## Standard Deployment

### Quick Deploy (Most Common)

```bash
# Deploy latest code from main branch
ssh BAP "cd /opt/basny && git pull && sudo docker-compose -f docker-compose.prod.yml up -d --build"
```

### Step-by-Step Deployment

1. **Connect to server**
   ```bash
   ssh BAP
   ```

2. **Navigate to application directory**
   ```bash
   cd /opt/basny
   ```

3. **Pull latest code**
   ```bash
   git pull origin main
   ```

4. **Rebuild and restart containers**
   ```bash
   sudo docker-compose -f docker-compose.prod.yml up -d --build
   ```

5. **Verify deployment**
   ```bash
   # Check container status
   sudo docker ps
   
   # View application logs
   sudo docker logs basny-app --tail 50
   
   # Test health endpoint
   curl http://localhost:4200/health
   curl https://bap.basny.org/health
   ```

## Common Operations

### View Logs

```bash
# Application logs
ssh BAP "sudo docker logs basny-app --tail 100 -f"

# Nginx access logs
ssh BAP "sudo docker logs basny-nginx --tail 100 -f"

# All containers
ssh BAP "cd /opt/basny && sudo docker-compose -f docker-compose.prod.yml logs --tail 100 -f"
```

### Restart Services

```bash
# Restart all services
ssh BAP "cd /opt/basny && sudo docker-compose -f docker-compose.prod.yml restart"

# Restart specific service
ssh BAP "cd /opt/basny && sudo docker-compose -f docker-compose.prod.yml restart app"
ssh BAP "cd /opt/basny && sudo docker-compose -f docker-compose.prod.yml restart nginx"
```

### Database Operations

```bash
# Backup database
ssh BAP "sqlite3 /mnt/basny-data/app/database/database.db '.backup /tmp/backup_$(date +%Y%m%d_%H%M%S).db'"

# Download backup to local
scp BAP:/tmp/backup_*.db ./backups/

# Run SQL query
ssh BAP "sqlite3 /mnt/basny-data/app/database/database.db 'SELECT COUNT(*) FROM members;'"

# Check database integrity
ssh BAP "sqlite3 /mnt/basny-data/app/database/database.db 'PRAGMA integrity_check;'"
```

### Update Configuration

```bash
# Edit production config (⚠️ Contains secrets - be careful!)
ssh BAP "sudo nano /mnt/basny-data/app/config/config.production.json"

# Verify file permissions (CRITICAL - must be 600)
ssh BAP "ls -la /mnt/basny-data/app/config/config.production.json"
# Should show: -rw------- 1001:65533

# Restart app after config change
ssh BAP "cd /opt/basny && sudo docker-compose -f docker-compose.prod.yml restart app"
```

## SSL Certificate Management

### Certificate Status

```bash
# Check certificate expiry
ssh BAP "sudo docker exec basny-certbot certbot certificates"

# View certificate details
ssh BAP "sudo openssl x509 -in /mnt/basny-data/nginx/certs/live/bap.basny.org/cert.pem -text -noout | grep -A2 'Validity'"

# Test SSL from external
echo | openssl s_client -connect bap.basny.org:443 -servername bap.basny.org 2>/dev/null | openssl x509 -noout -dates
```

### Manual Renewal (if needed)

```bash
# Force renewal
ssh BAP "sudo docker exec basny-certbot certbot renew --force-renewal"

# Reload nginx after renewal
ssh BAP "sudo docker exec basny-nginx nginx -s reload"

# Test renewal process (dry run)
ssh BAP "sudo docker exec basny-certbot certbot renew --dry-run"
```

### Auto-Renewal

- Certbot container automatically checks for renewal every 12 hours
- Certificates renew when within 30 days of expiry
- No manual intervention required under normal circumstances

## Nginx Configuration Updates

### Update nginx configuration

```bash
# Edit local config
vim nginx/conf.d/default.conf

# Copy to production and test
scp nginx/conf.d/default.conf BAP:/tmp/
ssh BAP "sudo cp /tmp/default.conf /opt/basny/nginx/conf.d/ && sudo docker exec basny-nginx nginx -t"

# Reload nginx (if test passed)
ssh BAP "sudo docker exec basny-nginx nginx -s reload"
```

### Common nginx operations

```bash
# Test configuration
ssh BAP "sudo docker exec basny-nginx nginx -t"

# View current config
ssh BAP "sudo docker exec basny-nginx cat /etc/nginx/conf.d/default.conf"

# Reload without downtime
ssh BAP "sudo docker exec basny-nginx nginx -s reload"

# Full restart
ssh BAP "cd /opt/basny && sudo docker-compose -f docker-compose.prod.yml restart nginx"
```

## Monitoring & Health Checks

### Health Checks

```bash
# Application health
curl https://bap.basny.org/health
# Expected: {"status":"healthy","timestamp":"2025-10-06T..."}

# Container health
ssh BAP "sudo docker ps --format 'table {{.Names}}\t{{.Status}}'"

# Disk usage
ssh BAP "df -h /mnt/basny-data"

# Memory usage
ssh BAP "free -h"

# CPU usage
ssh BAP "top -bn1 | head -20"
```

### CloudWatch Metrics (via AWS Console)

- CPU utilization
- Network in/out
- Disk read/write ops
- Status checks
- Custom application metrics

## Troubleshooting

### Container Issues

```bash
# View all container logs
ssh BAP "cd /opt/basny && sudo docker-compose -f docker-compose.prod.yml logs"

# Check container status
ssh BAP "sudo docker ps -a"

# Restart stuck container
ssh BAP "sudo docker restart basny-app"

# Rebuild from scratch
ssh BAP "cd /opt/basny && sudo docker-compose -f docker-compose.prod.yml down && sudo docker-compose -f docker-compose.prod.yml up -d --build"

# Remove and recreate containers
ssh BAP "cd /opt/basny && sudo docker-compose -f docker-compose.prod.yml down --volumes && sudo docker-compose -f docker-compose.prod.yml up -d --build"
```

### Build Issues

```bash
# Clean Docker build cache
ssh BAP "sudo docker builder prune -a"

# Check Docker disk usage
ssh BAP "sudo docker system df"

# Remove old images
ssh BAP "sudo docker image prune -a"
```

### Database Issues

```bash
# Check database integrity
ssh BAP "sqlite3 /mnt/basny-data/app/database/database.db 'PRAGMA integrity_check;'"

# Vacuum database (compact)
ssh BAP "sqlite3 /mnt/basny-data/app/database/database.db 'VACUUM;'"

# Check database size
ssh BAP "ls -lh /mnt/basny-data/app/database/database.db"

# Count records
ssh BAP "sqlite3 /mnt/basny-data/app/database/database.db 'SELECT COUNT(*) FROM submissions;'"
```

### Disk Space Issues

```bash
# Check disk usage by directory
ssh BAP "du -h --max-depth=1 /mnt/basny-data/ | sort -hr"

# Check Docker disk usage
ssh BAP "sudo docker system df"

# Clean Docker resources (⚠️ This removes unused containers, images, networks)
ssh BAP "sudo docker system prune -a --volumes"

# Check for large log files
ssh BAP "find /mnt/basny-data/nginx/logs -type f -size +100M -ls"
```

### SSL/HTTPS Issues

```bash
# Test SSL configuration
ssh BAP "sudo docker exec basny-nginx nginx -t"

# Check certificate status
ssh BAP "echo | openssl s_client -connect bap.basny.org:443 -servername bap.basny.org 2>/dev/null | openssl x509 -noout -dates"

# Verify DNS resolution
dig bap.basny.org +short
# Should return: 98.91.62.199

# Check if port 443 is open
nc -zv bap.basny.org 443
```

### Permission Issues

```bash
# Check file permissions on data volume
ssh BAP "ls -la /mnt/basny-data/app/config/"
ssh BAP "ls -la /mnt/basny-data/app/database/"

# Fix config permissions (must be 600, owned by nodejs user UID 1001)
ssh BAP "sudo chown 1001:65533 /mnt/basny-data/app/config/config.production.json && sudo chmod 600 /mnt/basny-data/app/config/config.production.json"

# Fix database permissions (must be 644, owned by nodejs user UID 1001)
ssh BAP "sudo chown 1001:65533 /mnt/basny-data/app/database/database.db && sudo chmod 644 /mnt/basny-data/app/database/database.db"
```

## Rollback Procedure

If deployment fails or introduces bugs:

### 1. Revert to Previous Code

```bash
# View recent commits
ssh BAP "cd /opt/basny && git log --oneline -10"

# Revert to specific commit
ssh BAP "cd /opt/basny && git reset --hard <commit-hash>"

# Or revert to previous commit
ssh BAP "cd /opt/basny && git reset --hard HEAD~1"
```

### 2. Rebuild Previous Version

```bash
ssh BAP "cd /opt/basny && sudo docker-compose -f docker-compose.prod.yml up -d --build"
```

### 3. Restore Database (if needed)

```bash
# List available backups
ssh BAP "ls -lh /tmp/backup_*.db"

# Restore specific backup
ssh BAP "sqlite3 /mnt/basny-data/app/database/database.db '.restore /tmp/backup_20251006_120000.db'"

# Restart application
ssh BAP "cd /opt/basny && sudo docker-compose -f docker-compose.prod.yml restart app"
```

### 4. Verify Rollback

```bash
# Check application health
curl https://bap.basny.org/health

# View current git commit
ssh BAP "cd /opt/basny && git log --oneline -1"

# Test critical functionality
curl https://bap.basny.org/
```

## Pre-Deployment Checklist

Before deploying to production:

- [ ] Code reviewed and tested locally
- [ ] All tests passing (`npm test`)
- [ ] Build succeeds (`npm run build`)
- [ ] Database migration tested (if applicable)
- [ ] Recent database backup exists
- [ ] Low-traffic time selected (if major changes)
- [ ] Rollback plan prepared
- [ ] Monitoring dashboard open

## Post-Deployment Checklist

After deploying:

- [ ] Health check returns 200 OK
- [ ] Application accessible at https://bap.basny.org
- [ ] All containers running (`docker ps`)
- [ ] No errors in logs (`docker logs basny-app`)
- [ ] Critical user flows tested
- [ ] SSL certificate valid
- [ ] Performance acceptable

## Security Notes

1. **SSH Access**: Only via private key (no password auth)
2. **Firewall**: Security group restricts ports 80/443/22 only
3. **SSL**: A+ rating with HSTS and security headers
4. **Updates**: Regular security updates via Docker image rebuilds
5. **Secrets**: Never commit to git, stored in `/mnt/basny-data/app/config/`
6. **File Permissions**: Critical files have restricted permissions (600/644)
7. **Sudo Usage**: Required for Docker operations only

## Related Documentation

- [Infrastructure Guide](Infrastructure-Guide) - AWS resources and critical resource protection
- [Monitoring & Logs](Monitoring-Logs) - Detailed logging and observability
- [Troubleshooting](Troubleshooting) - Common issues and solutions
- [Backup & Recovery](Backup-Recovery) - Data protection procedures

## Emergency Contacts

- **Primary**: File GitHub issue with `production` label
- **Infrastructure Issues**: Check CloudWatch alarms
- **DNS Management**: Contact domain administrator

---

**Last Updated:** November 2025
