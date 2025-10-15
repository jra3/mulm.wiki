# Monitoring & Logs

This guide explains how to monitor the Mulm application in production and access logs for debugging and analysis.

## Overview

The Mulm platform uses **Docker container logs** for application monitoring and **nginx logs** for access/error tracking.

**Production Environment:**
- Application logs via Docker (`basny-app` container)
- Nginx logs via Docker (`basny-nginx` container)
- All logs accessible via SSH

---

## Table of Contents

1. [Application Logs](#application-logs)
2. [Nginx Logs](#nginx-logs)
3. [Health Checks](#health-checks)
4. [Scheduled Tasks](#scheduled-tasks)
5. [Monitoring Metrics](#monitoring-metrics)
6. [Log Analysis](#log-analysis)
7. [Alerting](#alerting)

---

## Application Logs

### Viewing Real-Time Logs

**Follow application logs:**

```bash
ssh BAP "sudo docker logs basny-app --tail 100 -f"
```

**Options:**
- `--tail 100` - Show last 100 lines
- `-f` - Follow (real-time streaming)
- `--since 1h` - Logs from last hour
- `--since "2025-10-07"` - Logs since date

**Stop following:** Press `Ctrl+C`

### Log Levels

Application uses custom logger (`src/utils/logger.ts`):

```typescript
logger.info('Server started on port 4200');
logger.warn('R2 configuration not found. Image uploads disabled.');
logger.error('Failed to process image', error);
```

**Log format:**
```
[2025-10-07 14:30:25] INFO: Server started on port 4200
[2025-10-07 14:31:12] WARN: R2 configuration not found. Image uploads disabled.
[2025-10-07 14:35:45] ERROR: Failed to process image: Invalid magic bytes
```

### Common Log Messages

| Message | Meaning | Action |
|---------|---------|--------|
| `Server is running on http://0.0.0.0:4200` | App started successfully | None |
| `Migration XXX applied successfully` | Database migration ran | None |
| `R2 client initialized` | Image uploads enabled | None |
| `R2 configuration not found` | Image uploads disabled | Check R2 config |
| `Failed to initialize database` | Database error on startup | Check database file exists |
| `EADDRINUSE: address already in use` | Port 4200 already in use | Kill other process or restart |

### Searching Logs

**Search for errors:**

```bash
ssh BAP "sudo docker logs basny-app --since 24h | grep -i error"
```

**Search for specific user:**

```bash
ssh BAP "sudo docker logs basny-app | grep 'member_id: 123'"
```

**Search for submission approvals:**

```bash
ssh BAP "sudo docker logs basny-app | grep 'Submission approved'"
```

**Count occurrences:**

```bash
ssh BAP "sudo docker logs basny-app --since 1h | grep -c 'Login attempt'"
```

---

## Nginx Logs

### Access Logs

**View recent access logs:**

```bash
ssh BAP "sudo docker exec basny-nginx tail -100 /var/log/nginx/access.log"
```

**Follow access logs:**

```bash
ssh BAP "sudo docker exec basny-nginx tail -f /var/log/nginx/access.log"
```

**Log format:**
```
98.91.62.199 - - [07/Oct/2025:14:30:45 +0000] "GET /standings/fish HTTP/1.1" 200 3456 "https://bap.basny.org/" "Mozilla/5.0..."
```

**Fields:**
1. Client IP
2. Timestamp
3. HTTP method and path
4. Status code
5. Response size
6. Referrer
7. User agent

### Error Logs

**View nginx errors:**

```bash
ssh BAP "sudo docker exec basny-nginx tail -100 /var/log/nginx/error.log"
```

**Common errors:**

| Error | Meaning | Action |
|-------|---------|--------|
| `connect() failed (111: Connection refused)` | App container not running | Check `docker ps`, restart app |
| `upstream timed out` | App took too long to respond | Check app logs, may need restart |
| `limiting requests` | Rate limit triggered | Normal, or investigate if excessive |
| `SSL certificate error` | Certificate issue | Check cert expiration, renew if needed |

### Log Persistence

**Logs are stored on EBS volume:**

```bash
# Location on server
/mnt/basny-data/nginx/logs/
├── access.log
└── error.log
```

**Rotation (not yet implemented):**

Logs grow indefinitely. Consider adding log rotation:

```bash
# Create logrotate config
ssh BAP "sudo tee /etc/logrotate.d/nginx-docker > /dev/null" <<'EOF'
/mnt/basny-data/nginx/logs/*.log {
  daily
  missingok
  rotate 14
  compress
  delaycompress
  notifempty
  create 0640 nginx nginx
  sharedscripts
  postrotate
    docker exec basny-nginx nginx -s reopen
  endscript
}
EOF
```

---

## Health Checks

### Application Health Endpoint

**Check if app is running:**

```bash
curl https://bap.basny.org/health
```

**Expected response:**
```json
{
  "status": "healthy",
  "timestamp": "2025-10-07T14:30:45.123Z"
}
```

**Status codes:**
- `200 OK` - Application is healthy
- `503 Service Unavailable` - Application is down or starting

### Container Health

**Check all containers:**

```bash
ssh BAP "sudo docker ps"
```

**Expected output:**
```
CONTAINER ID   IMAGE              STATUS         PORTS
abc123...      basny-app:latest   Up 5 days      4200/tcp
def456...      nginx:alpine       Up 5 days      80/tcp, 443/tcp
ghi789...      certbot/certbot    Up 5 days
```

**Check specific container:**

```bash
ssh BAP "sudo docker ps | grep basny-app"
```

**Check container uptime:**

```bash
ssh BAP "sudo docker inspect basny-app | grep -A 5 State"
```

### Database Health

**Check database integrity:**

```bash
ssh BAP "sqlite3 /mnt/basny-data/app/database/database.db 'PRAGMA integrity_check;'"
# Should return: ok
```

**Check database size:**

```bash
ssh BAP "ls -lh /mnt/basny-data/app/database/database.db"
```

**Check table counts:**

```bash
ssh BAP "sqlite3 /mnt/basny-data/app/database/database.db \"
  SELECT 'members' as table_name, COUNT(*) as count FROM members
  UNION ALL
  SELECT 'submissions', COUNT(*) FROM submissions
  UNION ALL
  SELECT 'sessions', COUNT(*) FROM sessions;
\""
```

---

## Scheduled Tasks

### Overview

The Mulm application runs automated cleanup tasks to maintain database hygiene by removing expired temporary data. These tasks run in the background without user intervention.

**Implementation:**
- Located in `src/scheduled/cleanup.ts`
- Integrated into app startup in `src/index.ts`
- Uses native Node.js `setTimeout` and `setInterval`

### Schedule

**Immediate execution:**
- Cleanup runs immediately when the application starts
- Ensures expired data is removed after any downtime

**Daily execution:**
- Runs every day at **3:00 AM** server time
- Scheduled using calculated timeout to next 3 AM
- Recurring interval of 24 hours

**Typical duration:**
- Less than 1 second per execution
- Non-blocking, runs in background

### Data Cleanup

**1. Expired Password Reset Tokens**

Removes expired entries from `auth_codes` table:
- Password reset tokens expire after 1 hour
- Cleanup removes tokens where `expires_on < NOW()`
- Prevents token replay attacks

**2. Expired WebAuthn Challenges**

Removes expired entries from `webauthn_challenges` table:
- Authentication challenges expire after 5 minutes
- Cleanup removes challenges where `expires_on < NOW()`
- Prevents stale challenge accumulation

### Monitoring Cleanup Tasks

**Check cleanup logs:**

```bash
ssh BAP "sudo docker logs basny-app --since 24h | grep 'cleanup'"
```

**Expected log messages:**

```
Starting daily cleanup tasks
Deleted 3 expired auth codes
Deleted 12 expired WebAuthn challenges
Daily cleanup tasks completed successfully
Next cleanup scheduled for 2025-10-08T03:00:00.000Z
```

**Check for cleanup errors:**

```bash
ssh BAP "sudo docker logs basny-app | grep 'Error during daily cleanup'"
```

**Monitor table sizes:**

```bash
# Check auth_codes table
ssh BAP "sqlite3 /mnt/basny-data/app/database/database.db \"
  SELECT
    COUNT(*) as total,
    COUNT(CASE WHEN expires_on < datetime('now') THEN 1 END) as expired
  FROM auth_codes;
\""

# Check webauthn_challenges table
ssh BAP "sqlite3 /mnt/basny-data/app/database/database.db \"
  SELECT
    COUNT(*) as total,
    COUNT(CASE WHEN expires_on < datetime('now') THEN 1 END) as expired
  FROM webauthn_challenges;
\""
```

**Expected behavior:**
- `expired` count should be 0 after cleanup runs
- If `expired` count is high (>100), check cleanup logs for errors
- Tables should remain small (typically <50 rows each)

### Troubleshooting

**Cleanup not running:**

1. Check if cleanup was started:
   ```bash
   ssh BAP "sudo docker logs basny-app | grep 'cleanup scheduled'"
   ```

2. Check for startup errors:
   ```bash
   ssh BAP "sudo docker logs basny-app | grep -A 5 'Error during daily cleanup'"
   ```

3. Restart application if needed:
   ```bash
   ssh BAP "cd /opt/basny && sudo docker-compose -f docker-compose.prod.yml restart basny-app"
   ```

**Expired data accumulating:**

If expired data persists after cleanup should have run:

1. Verify cleanup executed:
   ```bash
   ssh BAP "sudo docker logs basny-app --since 24h | grep 'cleanup tasks completed'"
   ```

2. Check for database errors:
   ```bash
   ssh BAP "sudo docker logs basny-app | grep -i 'Failed to delete'"
   ```

3. Manually verify database integrity:
   ```bash
   ssh BAP "sqlite3 /mnt/basny-data/app/database/database.db 'PRAGMA integrity_check;'"
   ```

### Testing

**Test cleanup functionality:**

Run the cleanup test suite:
```bash
npm test -- src/__tests__/cleanup.test.ts
```

**Manual cleanup execution:**

To manually trigger cleanup (for testing):

```typescript
import { runDailyCleanup } from './scheduled/cleanup';
await runDailyCleanup();
```

---

## Monitoring Metrics

### System Resources

**Memory usage:**

```bash
ssh BAP "free -h"
```

**Output:**
```
              total        used        free      shared  buff/cache   available
Mem:          976Mi       456Mi       123Mi       8.0Mi       396Mi       398Mi
```

**Disk usage:**

```bash
ssh BAP "df -h /mnt/basny-data"
```

**Output:**
```
Filesystem      Size  Used Avail Use% Mounted on
/dev/xvdf       8.0G  2.1G  5.6G  28% /mnt/basny-data
```

**CPU usage:**

```bash
ssh BAP "top -bn1 | head -20"
```

### Application Metrics

**Request rate:**

```bash
# Count requests in last hour
ssh BAP "sudo docker exec basny-nginx tail -10000 /var/log/nginx/access.log | grep $(date +%d/%b/%Y:%H) | wc -l"
```

**Error rate:**

```bash
# Count 5xx errors in last hour
ssh BAP "sudo docker exec basny-nginx tail -10000 /var/log/nginx/access.log | grep $(date +%d/%b/%Y:%H) | grep ' 5[0-9][0-9] ' | wc -l"
```

**Response times (approximate):**

```bash
# Not directly available - would need nginx logging enhancements
# Or use external monitoring (see below)
```

### Database Metrics

**Submission queue size:**

```bash
ssh BAP "sqlite3 /mnt/basny-data/app/database/database.db \"
  SELECT COUNT(*) FROM submissions
  WHERE submitted_on IS NOT NULL
    AND approved_on IS NULL
    AND denied_on IS NULL;
\""
```

**Active sessions:**

```bash
ssh BAP "sqlite3 /mnt/basny-data/app/database/database.db \"
  SELECT COUNT(*) FROM sessions
  WHERE expires_on > datetime('now');
\""
```

---

## Log Analysis

### Analyzing Access Patterns

**Top pages by requests:**

```bash
ssh BAP "sudo docker exec basny-nginx tail -10000 /var/log/nginx/access.log | awk '{print \$7}' | sort | uniq -c | sort -rn | head -10"
```

**Top IP addresses:**

```bash
ssh BAP "sudo docker exec basny-nginx tail -10000 /var/log/nginx/access.log | awk '{print \$1}' | sort | uniq -c | sort -rn | head -10"
```

**Response status distribution:**

```bash
ssh BAP "sudo docker exec basny-nginx tail -10000 /var/log/nginx/access.log | awk '{print \$9}' | sort | uniq -c | sort -rn"
```

**Output example:**
```
   8456 200
    234 304
     12 404
      3 500
      1 502
```

### Finding Errors

**All 5xx errors (server errors):**

```bash
ssh BAP "sudo docker exec basny-nginx grep ' 5[0-9][0-9] ' /var/log/nginx/access.log | tail -20"
```

**All 4xx errors (client errors):**

```bash
ssh BAP "sudo docker exec basny-nginx grep ' 4[0-9][0-9] ' /var/log/nginx/access.log | tail -20"
```

**Slow requests (if timing enabled):**

Currently not logged. To enable, update nginx config:

```nginx
# nginx/conf.d/default.conf
log_format timed '$remote_addr - $remote_user [$time_local] '
                 '"$request" $status $body_bytes_sent '
                 '"$http_referer" "$http_user_agent" '
                 'rt=$request_time';

access_log /var/log/nginx/access.log timed;
```

### Correlating Logs

**Find app logs for specific request:**

1. Get timestamp from nginx access log
2. Search app logs for same timestamp
3. Look for related log entries

**Example:**

```bash
# 1. Find error in nginx
ssh BAP "sudo docker exec basny-nginx grep '500' /var/log/nginx/access.log | tail -1"
# Output: ... [07/Oct/2025:14:35:22 +0000] "POST /submissions" 500 ...

# 2. Search app logs around that time
ssh BAP "sudo docker logs basny-app --since '2025-10-07T14:35:00' --until '2025-10-07T14:36:00'"
```

---

## Alerting

### Manual Monitoring (Current)

**Daily checks:**
- [ ] Visit https://bap.basny.org/health
- [ ] Check container status: `ssh BAP "sudo docker ps"`
- [ ] Check disk space: `ssh BAP "df -h /mnt/basny-data"`
- [ ] Review error logs: `ssh BAP "sudo docker logs basny-app --since 24h | grep ERROR"`

### Automated Monitoring (Future)

**Recommended tools:**

**1. Uptime monitoring:**
- [UptimeRobot](https://uptimerobot.com/) - Free tier, checks /health endpoint
- [StatusCake](https://www.statuscake.com/) - Free tier
- [Pingdom](https://www.pingdom.com/) - Paid

**2. Log aggregation:**
- [Logtail](https://logtail.com/) - Docker log shipping
- AWS CloudWatch Logs - Native AWS integration
- [Papertrail](https://www.papertrail.com/) - Centralized logging

**3. APM (Application Performance Monitoring):**
- [New Relic](https://newrelic.com/) - Comprehensive APM
- [Datadog](https://www.datadoghq.com/) - Infrastructure + APM
- [Sentry](https://sentry.io/) - Error tracking

**4. Custom alerts:**

```bash
# Simple script to alert on errors
#!/bin/bash
ERROR_COUNT=$(ssh BAP "sudo docker logs basny-app --since 1h | grep -c ERROR")

if [ "$ERROR_COUNT" -gt 10 ]; then
  # Send email alert
  echo "High error rate: $ERROR_COUNT errors in last hour" | mail -s "BASNY Alert" admin@example.com
fi
```

### Health Check Script

**Create monitoring script:**

```bash
#!/bin/bash
# ~/scripts/check-basny-health.sh

echo "=== BASNY Health Check $(date) ==="

# 1. Check website
HTTP_STATUS=$(curl -s -o /dev/null -w "%{http_code}" https://bap.basny.org/health)
if [ "$HTTP_STATUS" = "200" ]; then
  echo "✅ Website: UP"
else
  echo "❌ Website: DOWN (HTTP $HTTP_STATUS)"
fi

# 2. Check containers
CONTAINERS=$(ssh BAP "sudo docker ps --filter 'name=basny' --format '{{.Names}}' | wc -l")
if [ "$CONTAINERS" = "3" ]; then
  echo "✅ Containers: All running (3/3)"
else
  echo "❌ Containers: Only $CONTAINERS/3 running"
fi

# 3. Check disk space
DISK_USAGE=$(ssh BAP "df -h /mnt/basny-data | tail -1 | awk '{print \$5}' | sed 's/%//'")
if [ "$DISK_USAGE" -lt 80 ]; then
  echo "✅ Disk: ${DISK_USAGE}% used"
else
  echo "⚠️  Disk: ${DISK_USAGE}% used (HIGH)"
fi

# 4. Check recent errors
ERROR_COUNT=$(ssh BAP "sudo docker logs basny-app --since 1h 2>&1 | grep -ci error")
if [ "$ERROR_COUNT" -lt 5 ]; then
  echo "✅ Errors: $ERROR_COUNT in last hour"
else
  echo "⚠️  Errors: $ERROR_COUNT in last hour (HIGH)"
fi

echo "=== End Health Check ==="
```

**Run manually:**
```bash
bash ~/scripts/check-basny-health.sh
```

**Schedule with cron:**
```bash
crontab -e

# Run every hour
0 * * * * /Users/john/scripts/check-basny-health.sh >> /Users/john/logs/basny-health.log 2>&1
```

---

## Log Analysis

### Performance Analysis

**Request distribution by endpoint:**

```bash
ssh BAP "sudo docker exec basny-nginx awk '{print \$7}' /var/log/nginx/access.log | sort | uniq -c | sort -rn | head -20"
```

**Output:**
```
   1234 /standings/fish
    876 /
    543 /species
    234 /api/species/search
    ...
```

**Traffic by hour:**

```bash
ssh BAP "sudo docker exec basny-nginx awk '{print \$4}' /var/log/nginx/access.log | cut -d: -f1-2 | sort | uniq -c"
```

### Error Analysis

**Group errors by type:**

```bash
ssh BAP "sudo docker logs basny-app --since 24h | grep ERROR | cut -d: -f3 | sort | uniq -c | sort -rn"
```

**Recent 500 errors with context:**

```bash
ssh BAP "sudo docker exec basny-nginx grep ' 500 ' /var/log/nginx/access.log | tail -5"
```

Then correlate with app logs to find root cause.

### Security Analysis

**Failed login attempts:**

```bash
ssh BAP "sudo docker logs basny-app --since 24h | grep 'Login attempt' | grep -c 'success: false'"
```

**Suspicious IPs (many 404s):**

```bash
ssh BAP "sudo docker exec basny-nginx grep ' 404 ' /var/log/nginx/access.log | awk '{print \$1}' | sort | uniq -c | sort -rn | head -10"
```

**Rate limit hits:**

```bash
ssh BAP "sudo docker exec basny-nginx grep 'limiting requests' /var/log/nginx/error.log | tail -20"
```

---

## Monitoring Dashboard (Future)

### Recommended Setup

**1. Prometheus + Grafana**

Collect and visualize metrics:
- Request rate
- Response times
- Error rates
- CPU/memory usage
- Database size

**2. CloudWatch (AWS Native)**

```bash
# Install CloudWatch agent
ssh BAP "wget https://s3.amazonaws.com/amazoncloudwatch-agent/ubuntu/amd64/latest/amazon-cloudwatch-agent.deb"
ssh BAP "sudo dpkg -i amazon-cloudwatch-agent.deb"

# Configure agent to ship Docker logs
```

**3. Custom Metrics Endpoint**

Add `/metrics` endpoint to application:

```typescript
app.get('/metrics', async (req, res) => {
  const metrics = {
    uptime: process.uptime(),
    memory: process.memoryUsage(),
    timestamp: new Date().toISOString(),
    database: {
      members: await db.get('SELECT COUNT(*) as count FROM members'),
      submissions: await db.get('SELECT COUNT(*) as count FROM submissions'),
    }
  };

  res.json(metrics);
});
```

---

## Troubleshooting with Logs

### Application Won't Start

**Check startup logs:**

```bash
ssh BAP "sudo docker logs basny-app --tail 50"
```

**Look for:**
- Database connection errors
- Missing configuration
- Port binding errors
- Migration failures

### Slow Performance

**Check for errors:**

```bash
ssh BAP "sudo docker logs basny-app --since 1h | grep -i 'slow\|timeout\|error'"
```

**Check resource usage:**

```bash
ssh BAP "top -bn1 | head -20"
```

**Check database locks:**

```bash
ssh BAP "sqlite3 /mnt/basny-data/app/database/database.db 'PRAGMA compile_options;' | grep THREADSAFE"
```

### Request Failures

**Find error in nginx log:**

```bash
ssh BAP "sudo docker exec basny-nginx grep ' 500 ' /var/log/nginx/access.log | tail -5"
```

**Correlate with app log:**

```bash
# Extract timestamp from nginx log
# Search app logs for that timestamp
ssh BAP "sudo docker logs basny-app --since '2025-10-07T14:35:00' --until '2025-10-07T14:36:00'"
```

---

## Log Cleanup

### Manual Cleanup

**When logs get too large:**

```bash
# Check log sizes
ssh BAP "sudo docker exec basny-nginx du -h /var/log/nginx/"

# Truncate old logs (be careful!)
ssh BAP "sudo docker exec basny-nginx sh -c 'echo > /var/log/nginx/access.log'"
ssh BAP "sudo docker exec basny-nginx sh -c 'echo > /var/log/nginx/error.log'"

# Or archive before truncating
ssh BAP "sudo docker exec basny-nginx tar -czf /var/log/nginx/archive-$(date +%Y%m%d).tar.gz /var/log/nginx/*.log"
```

### Automated Cleanup

**Logrotate (recommended):**

See [Log Persistence](#log-persistence) section above for logrotate configuration.

---

## Related Documentation

- [Production Deployment](./Production-Deployment) - Deployment procedures
- [Troubleshooting](./Troubleshooting) - Common issues
- [Infrastructure Guide](./Infrastructure-Guide) - AWS resources
- [Security Overview](./Security-Overview) - Security monitoring

---

**Last Updated:** October 2025
