# Backup & Recovery Guide

This guide covers backup strategies, recovery procedures, and disaster recovery for the Mulm Breeder Awards Program platform.

## Overview

The Mulm platform stores critical data in several locations:
- **SQLite database** - Member data, submissions, awards, sessions
- **Configuration files** - API keys, secrets, SMTP credentials
- **R2 storage** - User-uploaded images
- **SSL certificates** - Let's Encrypt certificates
- **Application code** - Git repository

**Production Data Location:** `/mnt/basny-data/` on AWS EBS volume (vol-0aba5b85a1582b2c0)

---

## Table of Contents

1. [What to Back Up](#what-to-back-up)
2. [Backup Strategies](#backup-strategies)
3. [Manual Backups](#manual-backups)
4. [Automated Backups](#automated-backups)
5. [Recovery Procedures](#recovery-procedures)
6. [Disaster Recovery](#disaster-recovery)
7. [Testing Backups](#testing-backups)

---

## What to Back Up

### Critical Data (Must Back Up)

| Data | Location | Backup Priority | Recovery Time Objective |
|------|----------|-----------------|------------------------|
| **SQLite Database** | `/mnt/basny-data/app/database/database.db` | **CRITICAL** | < 1 hour |
| **Production Config** | `/mnt/basny-data/app/config/config.production.json` | **CRITICAL** | < 1 hour |
| **SSL Certificates** | `/mnt/basny-data/nginx/certs/` | **HIGH** | < 4 hours |
| **R2 Images** | Cloudflare R2 bucket | **MEDIUM** | < 24 hours |

### Less Critical Data

| Data | Location | Notes |
|------|----------|-------|
| **Application Code** | Git repository | Already in version control |
| **Nginx Logs** | `/mnt/basny-data/nginx/logs/` | Can be regenerated |
| **Node Modules** | Installed via npm | Can be reinstalled |

### Data NOT to Back Up

- ❌ `node_modules/` - Reinstall via `npm install`
- ❌ `dist/` - Rebuild via `npm run build`
- ❌ Temporary files
- ❌ Log files (unless needed for debugging)

---

## Backup Strategies

### Recommended Schedule

| Backup Type | Frequency | Retention | Method |
|-------------|-----------|-----------|--------|
| **Database** | Daily | 30 days | Manual script or cron |
| **EBS Snapshot** | Weekly | 4 weeks | AWS Console or CLI |
| **Pre-deployment** | Before each deploy | Until next deploy | Manual |
| **Configuration** | On change | Keep latest + 1 previous | Manual |
| **SSL Certs** | Monthly | Until renewal | Manual or auto-backup |

### Storage Locations

**Current:**
- Primary: Production server (`/tmp/` for temp backups)
- Secondary: Local machine (via scp)
- **Missing:** Off-site automated backups

**Recommended Additions:**
- AWS S3 for automated daily backups
- Local encrypted storage
- Cloud backup service (Backblaze, etc.)

---

## Manual Backups

### Database Backup

**Production:**

```bash
# Create timestamped backup
ssh BAP "sqlite3 /mnt/basny-data/app/database/database.db '.backup /tmp/backup-$(date +%Y%m%d-%H%M%S).db'"

# Download backup to local machine
scp BAP:/tmp/backup-*.db ~/backups/mulm/

# Verify backup integrity
sqlite3 ~/backups/mulm/backup-*.db "PRAGMA integrity_check;"
# Should output: ok
```

**Development:**

```bash
# Backup dev database
sqlite3 database/database.db ".backup backup-$(date +%Y%m%d-%H%M%S).db"

# Or simple copy
cp database/database.db database/database.db.backup
```

### Configuration Backup

**Production:**

```bash
# Backup config file (contains secrets!)
ssh BAP "sudo cat /mnt/basny-data/app/config/config.production.json" > ~/backups/mulm/config-$(date +%Y%m%d).json

# Encrypt backup (recommended)
gpg -c ~/backups/mulm/config-$(date +%Y%m%d).json
# Enter passphrase when prompted

# Store encrypted file safely
# Delete unencrypted version
rm ~/backups/mulm/config-$(date +%Y%m%d).json
```

**⚠️ Security Warning:** Configuration contains API keys and secrets. Always encrypt before storing!

### SSL Certificate Backup

```bash
# Backup Let's Encrypt certificates
ssh BAP "sudo tar -czf /tmp/certs-backup-$(date +%Y%m%d).tar.gz /mnt/basny-data/nginx/certs/"

# Download
scp BAP:/tmp/certs-backup-*.tar.gz ~/backups/mulm/

# Clean up temp file
ssh BAP "rm /tmp/certs-backup-*.tar.gz"
```

### EBS Volume Snapshot

**Via AWS Console:**

1. Navigate to EC2 > Elastic Block Store > Volumes
2. Select volume: `vol-0aba5b85a1582b2c0`
3. Actions > Create Snapshot
4. Description: `BASNY-Backup-YYYY-MM-DD`
5. Add tags:
   - `Name`: `BASNY-Backup-YYYY-MM-DD`
   - `DoNotDelete`: `true`
6. Click "Create Snapshot"

**Via AWS CLI:**

```bash
aws --profile basny ec2 create-snapshot \
  --volume-id vol-0aba5b85a1582b2c0 \
  --description "Manual backup $(date +%Y-%m-%d)" \
  --tag-specifications 'ResourceType=snapshot,Tags=[{Key=Name,Value=BASNY-Manual-Backup},{Key=DoNotDelete,Value=true}]'
```

**Verify snapshot:**

```bash
aws --profile basny ec2 describe-snapshots \
  --owner-ids self \
  --filters "Name=volume-id,Values=vol-0aba5b85a1582b2c0" \
  --query 'Snapshots[*].[SnapshotId,StartTime,State,Progress]' \
  --output table
```

### R2 Image Backup

**Current:** R2 provides built-in redundancy, no manual backup needed.

**Optional - Download all images:**

```bash
# List all objects
aws s3 ls s3://mulm-uploads/submissions/ --recursive \
  --endpoint-url=https://<account-id>.r2.cloudflarestorage.com

# Download all (be careful - could be large!)
aws s3 sync s3://mulm-uploads/ ~/backups/mulm/r2-images/ \
  --endpoint-url=https://<account-id>.r2.cloudflarestorage.com
```

### Pre-Deployment Backup

**ALWAYS run before deploying:**

```bash
# 1. Create EBS snapshot
aws --profile basny ec2 create-snapshot \
  --volume-id vol-0aba5b85a1582b2c0 \
  --description "Pre-deployment backup $(date +%Y%m%d-%H%M%S)" \
  --tag-specifications 'ResourceType=snapshot,Tags=[{Key=Name,Value=BASNY-PreDeployment-Backup},{Key=DoNotDelete,Value=true}]'

# 2. Backup database
ssh BAP "sqlite3 /mnt/basny-data/app/database/database.db '.backup /tmp/backup-pre-deploy-$(date +%Y%m%d-%H%M%S).db'"

# 3. Download database backup
scp BAP:/tmp/backup-pre-deploy-*.db ~/backups/mulm/

# 4. Note current git commit
ssh BAP "cd /opt/basny && git log --oneline -1" > ~/backups/mulm/pre-deploy-commit.txt
```

---

## Automated Backups

### Production Backup System

**Overview:** Production uses a tiered backup system with automated rotation and integrity verification.

**Backup Scripts:**
- **`scripts/backup-database.sh`** - Creates backups using SQLite `.backup` command, verifies integrity, rotates old backups
- **`scripts/restore-database.sh`** - Interactive restore utility with automatic pre-restore safety backup
- **`scripts/backup-status.sh`** - Shows backup health, disk usage, and recent activity

**Directory Structure:**

```
/mnt/basny-data/backups/
├── hourly/       # Last 4 backups (every 6 hours)
├── daily/        # Last 7 backups (2 AM daily)
├── weekly/       # Last 4 backups (Sunday 3 AM)
├── monthly/      # Last 12 backups (1st of month, 4 AM)
├── pre-restore/  # Automatic pre-restore safety backups
└── backup.log    # All backup activity logs
```

**Retention Policy:**

| Type | Frequency | Retention | Schedule |
|------|-----------|-----------|----------|
| **Hourly** | Every 6 hours | Last 4 | 0 */6 * * * |
| **Daily** | Daily at 2 AM EST | Last 7 | 0 2 * * * |
| **Weekly** | Sunday at 3 AM EST | Last 4 | 0 3 * * 0 |
| **Monthly** | 1st of month at 4 AM EST | Last 12 | 0 4 1 * * |

### Backup Script Features

**Key Features:**
- ✅ SQLite-safe backups using `.backup` command (not `cp`)
- ✅ Immediate integrity verification (`PRAGMA integrity_check`)
- ✅ Automatic rotation based on retention policy
- ✅ Email alerts on failures (uses production SMTP config)
- ✅ Comprehensive logging to `/mnt/basny-data/backups/backup.log`
- ✅ Pre-restore safety backups (automatic before any restore)

**Storage Estimates:**
- Current database: ~3.1MB
- Hourly (4 backups): ~12MB
- Daily (7 backups): ~22MB
- Weekly (4 backups): ~12MB
- Monthly (12 backups): ~37MB
- **Total**: ~83MB (grows as database size increases)

### Setting Up Cron Jobs

**The backup scripts are already deployed to production. To set up automated backups:**

```bash
# Edit crontab on production server
ssh BAP "crontab -e"

# Add these lines:
# Hourly backups (every 6 hours)
0 */6 * * * /opt/basny/scripts/backup-database.sh hourly >> /mnt/basny-data/backups/backup.log 2>&1

# Daily backup at 2 AM EST
0 2 * * * /opt/basny/scripts/backup-database.sh daily >> /mnt/basny-data/backups/backup.log 2>&1

# Weekly backup on Sunday at 3 AM EST
0 3 * * 0 /opt/basny/scripts/backup-database.sh weekly >> /mnt/basny-data/backups/backup.log 2>&1

# Monthly backup on 1st at 4 AM EST
0 4 1 * * /opt/basny/scripts/backup-database.sh monthly >> /mnt/basny-data/backups/backup.log 2>&1
```

**Verify cron jobs:**

```bash
ssh BAP "crontab -l"
```

**Verify crond is running:**

```bash
ssh BAP "sudo systemctl status crond"
```

### Common Backup Operations

**Manual backup:**

```bash
# Create backup of any type (hourly, daily, weekly, monthly)
ssh BAP "/opt/basny/scripts/backup-database.sh hourly"
```

**Check backup status:**

```bash
# Shows backup health, disk usage, and recent activity
ssh BAP "/opt/basny/scripts/backup-status.sh"
```

**List available backups:**

```bash
ssh BAP "ls -lh /mnt/basny-data/backups/daily/"
ssh BAP "ls -lh /mnt/basny-data/backups/weekly/"
```

**Restore from backup (interactive):**

```bash
# Interactive restore with safety backup
ssh BAP "/opt/basny/scripts/restore-database.sh"
```

**Restore specific backup:**

```bash
ssh BAP "/opt/basny/scripts/restore-database.sh /mnt/basny-data/backups/daily/database_20251010_020000.db"
```

**View backup logs:**

```bash
# Tail the backup log
ssh BAP "tail -f /mnt/basny-data/backups/backup.log"

# Check recent backup activity
ssh BAP "tail -50 /mnt/basny-data/backups/backup.log"
```

**Test backup manually:**

```bash
ssh BAP "/opt/basny/scripts/backup-database.sh hourly"
```

**Verify backup integrity:**

```bash
ssh BAP "sqlite3 /mnt/basny-data/backups/hourly/database_TIMESTAMP.db 'PRAGMA integrity_check;'"
```

**Check disk space:**

```bash
ssh BAP "du -sh /mnt/basny-data/backups/"
```

### Offsite Backup (rsync)

**Rsync backups from production to your backup server:**

```bash
# One-time sync (run from backup server)
rsync -avz --delete BAP:/mnt/basny-data/backups/ /your/backup/location/

# Automated daily sync (add to crontab on backup server)
0 5 * * * rsync -avz --delete BAP:/mnt/basny-data/backups/ /your/backup/location/ >> /var/log/basny-rsync.log 2>&1
```

**Important Notes:**
- Backups run as `ec2-user`, ensure directory permissions are correct
- Email notifications require Node.js and production config with SMTP settings
- All backup operations log to `/mnt/basny-data/backups/backup.log`
- Restore script automatically creates pre-restore backup for safety
- The `--delete` flag in rsync ensures old rotated backups don't persist offsite

### Troubleshooting Automated Backups

**Check if cron jobs are installed:**

```bash
ssh BAP "crontab -l"
```

**Check if crond service is running:**

```bash
ssh BAP "sudo systemctl status crond"
```

**Check recent backup activity:**

```bash
ssh BAP "tail -50 /mnt/basny-data/backups/backup.log"
```

**Test backup script manually:**

```bash
ssh BAP "/opt/basny/scripts/backup-database.sh hourly"
```

**Check for errors in system log:**

```bash
ssh BAP "sudo grep -i backup /var/log/messages | tail -20"
```

### Daily Database Backup Script (Legacy)

**⚠️ Note:** The production backup system uses the enhanced scripts in `/opt/basny/scripts/`. The example below is for reference or custom setups.

**Create basic backup script:**

```bash
ssh BAP "sudo tee /opt/basny/scripts/backup-database-basic.sh > /dev/null" <<'EOF'
#!/bin/bash

# Configuration
BACKUP_DIR="/tmp/database-backups"
DB_FILE="/mnt/basny-data/app/database/database.db"
RETENTION_DAYS=30
DATE=$(date +%Y%m%d-%H%M%S)

# Create backup directory
mkdir -p "$BACKUP_DIR"

# Create backup
sqlite3 "$DB_FILE" ".backup $BACKUP_DIR/backup-$DATE.db"

# Verify backup integrity
if sqlite3 "$BACKUP_DIR/backup-$DATE.db" "PRAGMA integrity_check;" | grep -q "ok"; then
  echo "Backup successful: backup-$DATE.db"
else
  echo "Backup failed integrity check!"
  exit 1
fi

# Clean up old backups
find "$BACKUP_DIR" -name "backup-*.db" -mtime +$RETENTION_DAYS -delete

echo "Backup complete. Retained backups:"
ls -lh "$BACKUP_DIR"
EOF

# Make executable
ssh BAP "sudo chmod +x /opt/basny/scripts/backup-database-basic.sh"
```

**Test script:**

```bash
ssh BAP "sudo /opt/basny/scripts/backup-database-basic.sh"
```

### AWS S3 Upload (Optional Enhancement)

**Add S3 upload to backup script:**

```bash
# Install AWS CLI if not present
ssh BAP "which aws || sudo apt-get install -y awscli"

# Configure AWS credentials
ssh BAP "aws configure"

# Modify backup script to upload to S3
ssh BAP "sudo tee -a /opt/basny/scripts/backup-database.sh > /dev/null" <<'EOF'

# Upload to S3
aws s3 cp "$BACKUP_DIR/backup-$DATE.db" \
  s3://your-backup-bucket/mulm/database/ \
  --storage-class STANDARD_IA

echo "Uploaded to S3: s3://your-backup-bucket/mulm/database/backup-$DATE.db"
EOF
```

### Weekly EBS Snapshots (AWS CLI)

**Create snapshot script:**

```bash
cat > ~/scripts/weekly-snapshot.sh <<'EOF'
#!/bin/bash

VOLUME_ID="vol-0aba5b85a1582b2c0"
DATE=$(date +%Y-%m-%d)

aws --profile basny ec2 create-snapshot \
  --volume-id "$VOLUME_ID" \
  --description "Weekly automated backup $DATE" \
  --tag-specifications "ResourceType=snapshot,Tags=[{Key=Name,Value=BASNY-Weekly-$DATE},{Key=Automated,Value=true}]"

echo "Snapshot created for $DATE"
EOF

chmod +x ~/scripts/weekly-snapshot.sh
```

**Setup cron job (local machine):**

```bash
crontab -e

# Add: Run every Sunday at 3 AM
0 3 * * 0 /Users/john/scripts/weekly-snapshot.sh >> /Users/john/logs/snapshot.log 2>&1
```

---

## Recovery Procedures

### Database Recovery

**Scenario:** Database corrupted or data loss occurred

**Recovery Steps:**

```bash
# 1. Stop application
ssh BAP "cd /opt/basny && sudo docker-compose -f docker-compose.prod.yml down"

# 2. Backup current (possibly corrupt) database
ssh BAP "sudo cp /mnt/basny-data/app/database/database.db /tmp/database-corrupt-$(date +%Y%m%d).db"

# 3. Locate most recent backup
ssh BAP "ls -lht /tmp/database-backups/ | head -5"
# Or check local backups:
ls -lht ~/backups/mulm/*.db | head -5

# 4. Upload backup to production (if recovering from local)
scp ~/backups/mulm/backup-YYYYMMDD.db BAP:/tmp/restore.db

# 5. Verify backup integrity
ssh BAP "sqlite3 /tmp/restore.db 'PRAGMA integrity_check;'"
# Must return: ok

# 6. Restore database
ssh BAP "sudo cp /tmp/restore.db /mnt/basny-data/app/database/database.db"

# 7. Fix permissions (CRITICAL)
ssh BAP "sudo chown 1001:65533 /mnt/basny-data/app/database/database.db"
ssh BAP "sudo chmod 644 /mnt/basny-data/app/database/database.db"

# 8. Restart application
ssh BAP "cd /opt/basny && sudo docker-compose -f docker-compose.prod.yml up -d"

# 9. Verify application starts
ssh BAP "sudo docker logs basny-app --tail 50"

# 10. Test website
curl https://bap.basny.org/health
# Should return: {"status":"healthy"}
```

**Verify data:**

```bash
ssh BAP "sqlite3 /mnt/basny-data/app/database/database.db 'SELECT COUNT(*) FROM members;'"
ssh BAP "sqlite3 /mnt/basny-data/app/database/database.db 'SELECT COUNT(*) FROM submissions;'"
```

### Configuration Recovery

**Scenario:** Configuration file lost or corrupted

**Recovery Steps:**

```bash
# 1. Decrypt backup (if encrypted)
gpg -d ~/backups/mulm/config-YYYYMMDD.json.gpg > config-restored.json

# 2. Upload to production
scp config-restored.json BAP:/tmp/config.production.json

# 3. Move to correct location
ssh BAP "sudo mv /tmp/config.production.json /mnt/basny-data/app/config/config.production.json"

# 4. Fix permissions (CRITICAL - must be 600)
ssh BAP "sudo chown 1001:65533 /mnt/basny-data/app/config/config.production.json"
ssh BAP "sudo chmod 600 /mnt/basny-data/app/config/config.production.json"

# 5. Verify permissions
ssh BAP "ls -la /mnt/basny-data/app/config/config.production.json"
# Should show: -rw------- 1001:65533

# 6. Restart application
ssh BAP "cd /opt/basny && sudo docker-compose -f docker-compose.prod.yml restart app"

# 7. Verify
ssh BAP "sudo docker logs basny-app --tail 50 | grep -i config"
```

**Delete unencrypted local copy:**

```bash
rm config-restored.json
```

### SSL Certificate Recovery

**Scenario:** Certificates lost or expired

**Option 1: Restore from backup**

```bash
# 1. Upload backup
scp ~/backups/mulm/certs-backup-YYYYMMDD.tar.gz BAP:/tmp/

# 2. Extract
ssh BAP "sudo tar -xzf /tmp/certs-backup-YYYYMMDD.tar.gz -C /"

# 3. Reload nginx
ssh BAP "sudo docker exec basny-nginx nginx -s reload"

# 4. Test
curl -I https://bap.basny.org
# Should return: HTTP/2 200
```

**Option 2: Re-issue certificates (preferred)**

```bash
# 1. Ensure DNS points to correct IP
dig bap.basny.org +short
# Should return: 98.91.62.199

# 2. Run Let's Encrypt init script
ssh BAP "cd /opt/basny && sudo ./scripts/init-letsencrypt.sh"

# 3. Verify certificates installed
ssh BAP "sudo docker exec basny-certbot certbot certificates"

# 4. Reload nginx
ssh BAP "sudo docker exec basny-nginx nginx -s reload"
```

### EBS Volume Recovery

**Scenario:** EBS volume lost or corrupted (DISASTER)

**⚠️ This is a worst-case scenario. Follow carefully.**

**Prerequisites:**
- Recent EBS snapshot exists
- Know snapshot ID (check AWS Console or CLI)

**Recovery Steps:**

```bash
# 1. Find most recent snapshot
aws --profile basny ec2 describe-snapshots \
  --owner-ids self \
  --filters "Name=volume-id,Values=vol-0aba5b85a1582b2c0" \
  --query 'Snapshots | sort_by(@, &StartTime)[-1].[SnapshotId,StartTime,Description]' \
  --output table

# Note the snapshot ID (snap-XXXXXXXXX)

# 2. Create new volume from snapshot
aws --profile basny ec2 create-volume \
  --snapshot-id snap-XXXXXXXXX \
  --availability-zone us-east-1a \
  --volume-type gp3 \
  --tag-specifications 'ResourceType=volume,Tags=[{Key=Name,Value=BASNY-Data-Restored},{Key=DoNotDelete,Value=true}]'

# Note the new volume ID (vol-YYYYYYYYY)

# 3. Wait for volume to be available
aws --profile basny ec2 wait volume-available --volume-ids vol-YYYYYYYYY

# 4. Update SSM parameter with new volume ID
aws --profile basny ssm put-parameter \
  --name /basny/production/data-volume-id \
  --value vol-YYYYYYYYY \
  --overwrite

# 5. Redeploy CDK stack (attaches new volume to instance)
cd infrastructure
npm run cdk deploy -- --profile basny

# 6. SSH to instance and verify mount
ssh BAP "df -h /mnt/basny-data"
# Should show new volume mounted

# 7. Verify data integrity
ssh BAP "ls -la /mnt/basny-data/app/"
ssh BAP "sqlite3 /mnt/basny-data/app/database/database.db 'PRAGMA integrity_check;'"

# 8. Restart services
ssh BAP "cd /opt/basny && sudo docker-compose -f docker-compose.prod.yml up -d"

# 9. Verify application
curl https://bap.basny.org/health
```

**See:** [Infrastructure Guide - Recovery Procedures](./Infrastructure-Guide#recovery-procedures)

---

## Disaster Recovery

### Complete Infrastructure Loss

**Scenario:** EC2 instance terminated, all data lost

**Recovery Requirements:**
- Recent EBS snapshot
- Git repository accessible
- Configuration backup (encrypted)
- SSL can be re-issued

**Recovery Time Estimate:** 2-4 hours

**Steps:**

**1. Restore infrastructure via CDK**

```bash
cd infrastructure
npm run cdk deploy -- --profile basny
```

**2. Restore data volume from snapshot**

Follow [EBS Volume Recovery](#ebs-volume-recovery) steps above.

**3. Clone application code**

```bash
ssh BAP "cd /opt && sudo git clone https://github.com/jra3/mulm.git basny"
ssh BAP "cd /opt/basny && sudo git checkout main"
```

**4. Restore configuration**

```bash
# Decrypt and upload config
gpg -d ~/backups/mulm/config-latest.json.gpg > config.json
scp config.json BAP:/tmp/
ssh BAP "sudo mv /tmp/config.json /mnt/basny-data/app/config/config.production.json"
ssh BAP "sudo chown 1001:65533 /mnt/basny-data/app/config/config.production.json"
ssh BAP "sudo chmod 600 /mnt/basny-data/app/config/config.production.json"
rm config.json
```

**5. Re-issue SSL certificates**

```bash
ssh BAP "cd /opt/basny && sudo ./scripts/init-letsencrypt.sh"
```

**6. Start services**

```bash
ssh BAP "cd /opt/basny && sudo docker-compose -f docker-compose.prod.yml up -d --build"
```

**7. Verify**

```bash
curl https://bap.basny.org/health
```

**8. Notify users if downtime occurred**

### Rollback After Bad Deployment

**Scenario:** Deployment broke production

**Quick Rollback:**

```bash
# 1. Check recent commits
ssh BAP "cd /opt/basny && git log --oneline -10"

# 2. Revert to previous commit
ssh BAP "cd /opt/basny && git reset --hard HEAD~1"

# 3. Rebuild
ssh BAP "cd /opt/basny && sudo docker-compose -f docker-compose.prod.yml up -d --build"

# 4. Verify
curl https://bap.basny.org/health
```

**If database migration caused issue:**

```bash
# 1. Stop app
ssh BAP "cd /opt/basny && sudo docker-compose -f docker-compose.prod.yml down"

# 2. Restore pre-deployment database backup
scp ~/backups/mulm/backup-pre-deploy-YYYYMMDD.db BAP:/tmp/restore.db
ssh BAP "sudo cp /tmp/restore.db /mnt/basny-data/app/database/database.db"
ssh BAP "sudo chown 1001:65533 /mnt/basny-data/app/database/database.db"

# 3. Revert code
ssh BAP "cd /opt/basny && git reset --hard <commit-before-migration>"

# 4. Restart
ssh BAP "cd /opt/basny && sudo docker-compose -f docker-compose.prod.yml up -d --build"
```

---

## Testing Backups

### Verify Database Backup

```bash
# 1. Check integrity
sqlite3 backup-file.db "PRAGMA integrity_check;"
# Must return: ok

# 2. Check record counts
sqlite3 backup-file.db "SELECT COUNT(*) FROM members;"
sqlite3 backup-file.db "SELECT COUNT(*) FROM submissions;"

# 3. Check schema version
sqlite3 backup-file.db "SELECT name FROM migrations ORDER BY id DESC LIMIT 1;"
```

### Test Recovery Process

**Quarterly recovery drill (recommended):**

```bash
# 1. Create test environment
# Use separate EC2 instance or local Docker

# 2. Restore latest backup
# Follow recovery procedures

# 3. Verify application functions
# Test login, submissions, admin features

# 4. Document time taken
# Update RTO estimates

# 5. Note any issues
# Update recovery procedures
```

### Backup Checklist

**Monthly verification:**

- [ ] Database backup exists and is recent (< 24 hours)
- [ ] Backup passes integrity check
- [ ] Configuration backup is encrypted
- [ ] EBS snapshot exists (< 7 days)
- [ ] SSL certificates valid (> 30 days remaining)
- [ ] Recovery documentation is up to date
- [ ] Access to AWS console verified
- [ ] SSH keys accessible
- [ ] Git repository accessible

---

## Backup Best Practices

### DO

✅ **Automate backups** - Manual backups get forgotten
✅ **Verify integrity** - Run `PRAGMA integrity_check` on every backup
✅ **Encrypt sensitive data** - Especially configuration files
✅ **Store off-site** - Local + cloud storage
✅ **Test recovery** - Quarterly drills
✅ **Document procedures** - Keep this guide updated
✅ **Pre-deployment backups** - ALWAYS before deploying
✅ **Monitor backup jobs** - Set up alerts for failures

### DON'T

❌ **Trust backups blindly** - Verify they work
❌ **Store passwords unencrypted** - Always encrypt config backups
❌ **Keep only one backup** - 3-2-1 rule (3 copies, 2 media types, 1 off-site)
❌ **Forget to test restore** - Backup without tested recovery is useless
❌ **Skip pre-deployment backups** - Most common regret
❌ **Leave backups on production server** - Download to safe location

---

## Recovery Time Objectives

| Scenario | RTO | RPO | Notes |
|----------|-----|-----|-------|
| Database corruption | 1 hour | 1 day | Restore from daily backup |
| Configuration loss | 30 min | 0 | Restore from encrypted backup |
| SSL certificate loss | 4 hours | 0 | Re-issue via Let's Encrypt |
| Complete infrastructure loss | 4 hours | 1 week | Restore from EBS snapshot |
| Bad deployment | 15 min | 0 | Git rollback + container rebuild |

**RTO (Recovery Time Objective):** Maximum acceptable downtime
**RPO (Recovery Point Objective):** Maximum acceptable data loss

---

## Related Documentation

- [Production Deployment](./Production-Deployment) - Deployment procedures
- [Infrastructure Guide](./Infrastructure-Guide) - AWS resources and CDK
- [Troubleshooting](./Troubleshooting) - Common issues
- [Database Schema](./Database-Schema) - Database structure

---

**Last Updated:** October 2025
