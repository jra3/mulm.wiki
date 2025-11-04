# Troubleshooting Guide

This guide covers common issues you may encounter while developing, testing, or running the Mulm application in production.

## Table of Contents

- [Development Issues](#development-issues)
- [Database Issues](#database-issues)
- [Testing Issues](#testing-issues)
- [Deployment Issues](#deployment-issues)
- [Production Issues](#production-issues)
- [Image Upload Issues](#image-upload-issues)
- [Email Issues](#email-issues)

---

## Development Issues

### Port Already in Use

**Symptoms:**
```
Error: listen EADDRINUSE: address already in use :::4200
```

**Cause:** Another process is using port 4200

**Solution:**

**Option 1: Kill the process**
```bash
# Find process ID
lsof -ti:4200

# Kill it
kill -9 $(lsof -ti:4200)

# Restart dev server
npm run dev
```

**Option 2: Use different port**
```typescript
// src/index.ts
const PORT = process.env.PORT || 4201; // Change port
```

---

### Module Not Found Errors

**Symptoms:**
```
Cannot find module '@/utils/logger'
Error: Cannot find module '../db/conn'
```

**Cause:** TypeScript path aliases not resolving or missing build

**Solution:**

```bash
# Rebuild TypeScript
npm run build

# Check tsconfig.json paths configuration
# Verify "paths" section exists:
{
  "compilerOptions": {
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}

# Restart dev server
npm run dev
```

---

### CSS Not Updating

**Symptoms:**
- Tailwind CSS changes don't appear
- Styles from `src/**/*.css` not applied

**Cause:** PostCSS not rebuilding or browser caching

**Solution:**

**1. Check PostCSS is running:**
```bash
# Terminal should show:
# [postcss] Rebuilding...
# [postcss] Done
```

**2. Hard refresh browser:**
- Chrome/Edge: Ctrl+Shift+R (Cmd+Shift+R on Mac)
- Firefox: Ctrl+F5 (Cmd+Shift+R on Mac)

**3. Verify CSS file generated:**
```bash
ls -la public/index.css
# Should exist and have recent timestamp
```

**4. Restart dev server:**
```bash
# Ctrl+C to stop
npm run dev
```

---

### Hot Reload Not Working

**Symptoms:**
- Edit TypeScript file, server doesn't restart
- Edit CSS file, styles don't rebuild

**Cause:** Nodemon or PostCSS watch not running

**Solution:**

**1. Check dev server started correctly:**
```bash
npm run dev

# Should see both:
# [nodemon] starting `tsx src/index.ts`
# [postcss] watching...
```

**2. Check file is being watched:**
```bash
# Nodemon watches: src/**/*.ts
# PostCSS watches: src/**/*.css
```

**3. Restart with verbose logging:**
```bash
DEBUG=* npm run dev
```

**4. Try manual restart:**
```bash
# Ctrl+C
npm run dev
```

---

### Pug Template Errors

**Symptoms:**
```
Error: src/views/submit.pug:45
unexpected text "class"
```

**Cause:** Invalid Pug syntax, usually Tailwind class chains

**Common Errors:**

**❌ Mixed quotes:**
```pug
div(class="max-w-4xl" id='container')
```

**✅ Fix - Use consistent double quotes:**
```pug
div(class="max-w-4xl" id="container")
```

**❌ Long class chains:**
```pug
div(class="bg-gradient-to-r from-yellow-50 to-amber-50 rounded-lg shadow-lg p-6 mb-4 flex items-center justify-between")
```

**✅ Fix - Break into multiple lines:**
```pug
div(
  class="bg-gradient-to-r from-yellow-50 to-amber-50" +
        " rounded-lg shadow-lg p-6 mb-4" +
        " flex items-center justify-between"
)
```

**❌ Dot notation with modifiers:**
```pug
div.hover:bg-blue-500.md:flex
```

**✅ Fix - Use class attribute:**
```pug
div(class="hover:bg-blue-500 md:flex")
```

**See:** [src/views/README.md - Pug Template Guidelines](../src/views/README.md#pug-template-guidelines)

---

## Database Issues

### Database Locked

**Symptoms:**
```
Error: SQLITE_BUSY: database is locked
```

**Cause:** Multiple connections or external tools holding locks

**Solution:**

**1. Close all database connections:**
- Close `sqlite3` CLI if open
- Close DB Browser for SQLite
- Close TablePlus or other GUI tools
- Stop all running instances of the app

**2. Check for stuck processes:**
```bash
lsof database/database.db
# Kill any processes listed
```

**3. Restart dev server:**
```bash
npm run dev
```

**4. If problem persists, restart computer**

---

### Migration Failed

**Symptoms:**
```
Migration 016-my-feature.sql failed: syntax error near "ALTER"
```

**Cause:** Invalid SQL syntax or missing section markers

**Solution:**

**1. Check migration file format:**
```sql
-- Up

ALTER TABLE submissions ADD COLUMN my_field TEXT;

-- Down

DROP INDEX IF EXISTS idx_my_field;
```

**Required:**
- `-- Up` marker (exactly this text)
- `-- Down` marker
- Valid SQL syntax

**2. Test SQL manually:**
```bash
sqlite3 database/database.db

sqlite> -- Paste your SQL here
sqlite> ALTER TABLE submissions ADD COLUMN my_field TEXT;
```

**3. Common SQLite limitations:**
- ❌ `DROP COLUMN` not supported
- ❌ `ALTER COLUMN` not supported
- ❌ `ADD CONSTRAINT` to existing column not supported
- ✅ `ADD COLUMN` supported
- ✅ `CREATE INDEX` supported
- ✅ `DROP TABLE` supported

**4. Reset database if needed:**
```bash
# Backup first!
cp database/database.db database/database.db.backup

# Delete and recreate
rm database/database.db
npm run dev
```

**See:** [Migration Guide](./Migration-Guide)

---

### Foreign Key Constraint Violations

**Symptoms:**
```
Error: FOREIGN KEY constraint failed
```

**Cause:** Trying to insert/update with invalid foreign key reference

**Common Scenarios:**

**1. Referenced record doesn't exist:**
```sql
-- Fails if member_id=999 doesn't exist
INSERT INTO submissions (member_id, ...) VALUES (999, ...);
```

**Solution:** Ensure referenced record exists first:
```sql
-- Create member first
INSERT INTO members (id, contact_email, display_name) VALUES (999, 'test@example.com', 'Test');

-- Then create submission
INSERT INTO submissions (member_id, ...) VALUES (999, ...);
```

**2. Foreign keys not enabled:**
```sql
-- Check if enabled
PRAGMA foreign_keys;
-- Should return: 1

-- Enable if disabled
PRAGMA foreign_keys = ON;
```

**In tests, always enable foreign keys:**
```typescript
beforeEach(async () => {
  db = await open({ filename: ':memory:', driver: sqlite3.Database });
  await db.exec('PRAGMA foreign_keys = ON;'); // Important!
  // ...
});
```

---

### Unique Constraint Violations

**Symptoms:**
```
Error: UNIQUE constraint failed: members.contact_email
```

**Cause:** Trying to insert duplicate value in unique column

**Solution:**

**Option 1: Use different value**
```typescript
// Generate unique email for tests
const email = `test-${Date.now()}-${Math.random()}@test.com`;
```

**Option 2: Use INSERT OR IGNORE**
```sql
INSERT OR IGNORE INTO members (contact_email, display_name)
VALUES ('test@example.com', 'Test User');
```

**Option 3: Check if exists first**
```sql
-- Only insert if doesn't exist
INSERT INTO members (contact_email, display_name)
SELECT 'test@example.com', 'Test User'
WHERE NOT EXISTS (
  SELECT 1 FROM members WHERE contact_email = 'test@example.com'
);
```

---

### Database Corruption

**Symptoms:**
```
Error: database disk image is malformed
```

**Cause:** Unexpected shutdown, disk failure, or SQLite bug

**Solution:**

**1. Check integrity:**
```bash
sqlite3 database/database.db "PRAGMA integrity_check;"
# Should return: ok
```

**2. If corrupted, restore from backup:**
```bash
# Development
cp database/database.db.backup database/database.db

# Production
scp BAP:/tmp/backup-latest.db ./
# Follow recovery procedures
```

**3. If no backup, try recovery:**
```bash
sqlite3 database/database.db ".recover" > recovered.sql
sqlite3 new-database.db < recovered.sql
```

**Prevention:**
- Regular backups
- Graceful shutdown (Ctrl+C, not kill -9)
- Use `PRAGMA journal_mode=WAL;` for better concurrency

**See:** [Backup-Recovery Guide](./Backup-Recovery)

---

## Testing Issues

### Tests Hang or Don't Exit

**Symptoms:**
- `npm test` runs but never completes
- Process hangs after tests finish

**Cause:** Database connections not closed

**Solution:**

**Ensure cleanup in afterEach:**
```typescript
afterEach(async () => {
  if (db) {
    await db.close(); // Must close!
  }
});
```

**Check for unclosed connections:**
```typescript
// Bad - connection never closed
test('my test', async () => {
  const db = await open({...});
  // ... test code ...
  // Missing: await db.close();
});

// Good - cleanup in afterEach
let db: Database;

beforeEach(async () => {
  db = await open({...});
});

afterEach(async () => {
  await db.close();
});
```

**Force exit if needed:**
```bash
# Ctrl+C to stop hung tests
```

---

### Tests Failing After Schema Change

**Symptoms:**
- Tests worked before, now failing
- Error: `no such column: new_field`

**Cause:** Test database schema out of sync with migrations

**Solution:**

**Tests use fresh database each time:**
```typescript
beforeEach(async () => {
  db = await open({ filename: ':memory:', driver: sqlite3.Database });
  await db.migrate({ migrationsPath: './db/migrations' }); // Applies ALL migrations
  // ...
});
```

**If tests fail after adding migration:**
1. Verify migration file is in `db/migrations/`
2. Verify migration follows naming pattern: `NNN-description.sql`
3. Restart tests (fresh database will include new migration)

**Check migration was applied:**
```typescript
test('verify schema', async () => {
  const tables = await db.all("SELECT name FROM sqlite_master WHERE type='table'");
  console.log('Tables:', tables);

  const columns = await db.all("PRAGMA table_info(submissions)");
  console.log('Columns:', columns);
});
```

---

### Mock Functions Not Working

**Symptoms:**
- `mock.fn()` not tracking calls
- Assertions on mock calls fail

**Cause:** Using wrong mock or not importing correctly

**Solution:**

```typescript
import { mock } from 'node:test'; // Correct import

const mockCallback = mock.fn();

functionUnderTest(mockCallback);

// Check it was called
assert.strictEqual(mockCallback.mock.calls.length, 1);
assert.deepStrictEqual(mockCallback.mock.calls[0].arguments, ['expected', 'args']);
```

**Common mistake:**
```typescript
// ❌ Wrong - creating plain function
const mockCallback = () => {};

// ✅ Correct - using node:test mock
import { mock } from 'node:test';
const mockCallback = mock.fn();
```

**See:** [Testing Guide - Mocking](./Testing-Guide#mocking-strategies)

---

## Deployment Issues

### Docker Build Fails

**Symptoms:**
```
ERROR [stage-1 5/7] RUN npm run build
```

**Cause:** Build errors or missing dependencies

**Solution:**

**1. Check build locally:**
```bash
npm run build
# Should succeed without errors
```

**2. Check Dockerfile:**
```dockerfile
# Ensure dependencies installed before build
RUN npm ci
RUN npm run build
```

**3. Check .dockerignore:**
```
node_modules/
dist/
```

**4. Rebuild with no cache:**
```bash
ssh BAP "cd /opt/basny && sudo docker-compose -f docker-compose.prod.yml build --no-cache"
```

---

### Container Won't Start

**Symptoms:**
```
basny-app exited with code 1
```

**Cause:** Application crash on startup

**Solution:**

**1. Check logs:**
```bash
ssh BAP "sudo docker logs basny-app --tail 100"
```

**2. Common issues:**
- Config file missing or invalid
- Database file permissions wrong
- Port already in use
- Missing environment variables

**3. Check config permissions:**
```bash
ssh BAP "ls -la /mnt/basny-data/app/config/config.production.json"
# Should be: -rw------- 1001:65533
```

**4. Check database permissions:**
```bash
ssh BAP "ls -la /mnt/basny-data/app/database/database.db"
# Should be: -rw-r--r-- 1001:65533
```

**5. Fix permissions:**
```bash
ssh BAP "sudo chown 1001:65533 /mnt/basny-data/app/config/config.production.json"
ssh BAP "sudo chmod 600 /mnt/basny-data/app/config/config.production.json"
```

**See:** [Production Deployment - Troubleshooting](./Production-Deployment#troubleshooting)

---

### Nginx Returns 502 Bad Gateway

**Symptoms:**
- Browser shows "502 Bad Gateway"
- Nginx error log: `connect() failed`

**Cause:** Application container not running or not accessible

**Solution:**

**1. Check app container:**
```bash
ssh BAP "sudo docker ps | grep basny-app"
# Should show as "Up"
```

**2. If not running, check logs:**
```bash
ssh BAP "sudo docker logs basny-app --tail 50"
```

**3. Restart app container:**
```bash
ssh BAP "cd /opt/basny && sudo docker-compose -f docker-compose.prod.yml restart app"
```

**4. Check app is listening:**
```bash
ssh BAP "sudo docker exec basny-app netstat -tlnp | grep 4200"
# Should show app listening on 4200
```

**5. Check nginx config:**
```bash
ssh BAP "sudo docker exec basny-nginx nginx -t"
# Should return: configuration file ... test is successful
```

---

## Production Issues

### Application Not Responding

**Symptoms:**
- Website times out
- Health check fails

**Solution:**

**1. Check container status:**
```bash
ssh BAP "sudo docker ps"
# All 3 containers should be "Up"
```

**2. Restart containers:**
```bash
ssh BAP "cd /opt/basny && sudo docker-compose -f docker-compose.prod.yml restart"
```

**3. Check logs:**
```bash
ssh BAP "sudo docker logs basny-app --tail 100 -f"
```

**4. Check system resources:**
```bash
ssh BAP "free -h"        # Memory
ssh BAP "df -h"          # Disk space
ssh BAP "top -bn1 | head -20"  # CPU
```

**5. If out of memory, restart:**
```bash
ssh BAP "sudo reboot"
# Wait 2-3 minutes for restart
```

---

### SSL Certificate Expired

**Symptoms:**
- Browser warning: "Your connection is not private"
- Certificate expiration error

**Cause:** Let's Encrypt certificate not renewed

**Solution:**

**1. Check certificate status:**
```bash
ssh BAP "sudo docker exec basny-certbot certbot certificates"
# Check expiry date
```

**2. Renew manually:**
```bash
ssh BAP "sudo docker exec basny-certbot certbot renew"
```

**3. Reload nginx:**
```bash
ssh BAP "sudo docker exec basny-nginx nginx -s reload"
```

**4. If renewal fails:**
```bash
# Re-run init script
ssh BAP "cd /opt/basny && sudo ./scripts/init-letsencrypt.sh"
```

**Prevention:** Certbot should auto-renew via cron. Check:
```bash
ssh BAP "sudo docker exec basny-certbot crontab -l"
```

---

### Database Growing Too Large

**Symptoms:**
- `/mnt/basny-data` nearly full
- Slow database queries

**Solution:**

**1. Check database size:**
```bash
ssh BAP "ls -lh /mnt/basny-data/app/database/database.db"
```

**2. Vacuum database:**
```bash
ssh BAP "sqlite3 /mnt/basny-data/app/database/database.db 'VACUUM;'"
```

**3. Check for large tables:**
```bash
ssh BAP "sqlite3 /mnt/basny-data/app/database/database.db \"
SELECT name, COUNT(*) FROM (
  SELECT 'members' as name FROM members UNION ALL
  SELECT 'submissions' FROM submissions UNION ALL
  SELECT 'sessions' FROM sessions
) GROUP BY name;
\""
```

**4. Clean old sessions:**
```bash
ssh BAP "sqlite3 /mnt/basny-data/app/database/database.db \"
DELETE FROM sessions WHERE expires_on < datetime('now');
\""
```

**5. Clean old auth codes:**
```bash
ssh BAP "sqlite3 /mnt/basny-data/app/database/database.db \"
DELETE FROM auth_codes WHERE expires_on < datetime('now');
\""
```

---

## Image Upload Issues

### Uploads Failing

**Symptoms:**
- Upload button doesn't work
- Error: "Image upload service is not configured"

**Cause:** R2 not configured or credentials invalid

**Solution:**

**1. Check R2 configuration:**
```bash
# Development
cat src/config.json | jq '.s3Url, .s3Bucket'

# Production
ssh BAP "cat /mnt/basny-data/app/config/config.production.json" | jq '.s3Url, .s3Bucket'
```

**2. Verify R2 credentials:**
- Log in to Cloudflare dashboard
- Check R2 bucket exists
- Check API token is valid

**3. Test R2 connection:**
```bash
# Using AWS CLI with R2 endpoint
aws s3 ls s3://your-bucket/ --endpoint-url=https://your-account.r2.cloudflarestorage.com
```

**4. Check application logs:**
```bash
# Development
npm run dev
# Look for: "R2 client initialized"

# Production
ssh BAP "sudo docker logs basny-app | grep R2"
```

---

### Images Not Displaying

**Symptoms:**
- Upload succeeds
- Images show broken icon

**Cause:** R2 bucket not public or wrong URL

**Solution:**

**1. Check R2 public access:**
- Cloudflare dashboard > R2 > bucket
- Settings > Public Access: Enabled

**2. Check public URL:**
```json
{
  "r2PublicUrl": "https://pub-xxxxx.r2.dev"
}
```

**3. Test image URL directly:**
```bash
curl -I https://pub-xxxxx.r2.dev/submissions/1/1/image.jpg
# Should return: 200 OK
```

**4. Check CORS settings:**
```json
{
  "AllowedOrigins": ["https://bap.basny.org"],
  "AllowedMethods": ["GET"],
  "AllowedHeaders": ["*"]
}
```

**See:** [Image Upload Guide](./Image-Upload-Guide)

---

### Image Processing Fails

**Symptoms:**
- Error: "Processing failed"
- Error: "Invalid image format"

**Cause:** Corrupt image or Sharp library error

**Solution:**

**1. Check image is valid:**
```bash
file uploaded-image.jpg
# Should show: "JPEG image data"
```

**2. Check Sharp is installed:**
```bash
npm list sharp
# Should show version
```

**3. Reinstall Sharp:**
```bash
npm uninstall sharp
npm install sharp
```

**4. Check magic bytes validation:**
- JPEG: `FF D8 FF`
- PNG: `89 50 4E 47`
- WebP: `RIFF....WEBP`

**5. Test with different image:**
- Try simple JPEG
- Check image isn't corrupted

---

## Email Issues

### Emails Not Sending

**Symptoms:**
- No email received
- No errors in logs

**Cause:** SMTP not configured or wrong credentials

**Solution:**

**1. Check SMTP configuration:**
```json
{
  "smtpHost": "smtp.gmail.com",
  "smtpPort": 587,
  "smtpSecure": false,
  "smtpPassword": "app-password",
  "fromEmail": "your-email@gmail.com"
}
```

**2. Check application logs:**
```bash
# Development
npm run dev
# Look for email send attempts

# Production
ssh BAP "sudo docker logs basny-app | grep -i email"
```

**3. Test SMTP connection:**
```bash
telnet smtp.gmail.com 587
# Should connect
```

**4. Common Gmail issues:**
- Enable "Less secure app access" (deprecated)
- Use app-specific password (recommended)
- Enable 2FA first, then generate app password

**5. Check spam folder**

**6. Use test email service:**
- [Mailtrap.io](https://mailtrap.io/) for development
- Catches all emails without sending

---

### Emails Go to Spam

**Symptoms:**
- Emails arrive but in spam folder

**Cause:** SPF/DKIM not configured

**Solution:**

**1. Add SPF record to DNS:**
```
v=spf1 include:_spf.google.com ~all
```

**2. Add DKIM record (if using Gmail):**
- Google Workspace > Apps > Gmail > Authenticate email

**3. Set proper From address:**
```json
{
  "fromEmail": "noreply@yourdomain.com"
}
```

**4. Avoid spam triggers:**
- Don't use all caps in subject
- Include unsubscribe link
- Send from domain you control

---

## Getting Additional Help

### Check Logs First

**Development:**
```bash
npm run dev
# Logs appear in terminal
```

**Production:**
```bash
ssh BAP "sudo docker logs basny-app --tail 100 -f"
ssh BAP "sudo docker logs basny-nginx --tail 100 -f"
```

### Enable Debug Logging

**Development:**
```bash
DEBUG=* npm run dev
```

**Production:**
```bash
# Edit docker-compose.prod.yml
environment:
  - NODE_ENV=production
  - DEBUG=*  # Add this
```

### Search Documentation

- [Database Schema](./Database-Schema)
- [Migration Guide](./Migration-Guide)
- [Testing Guide](./Testing-Guide)
- [Production Deployment](./Production-Deployment)
- [Infrastructure Guide](./Infrastructure-Guide)
- [CLAUDE.md](../CLAUDE.md)

### File an Issue

If you can't resolve the issue:

1. **Check existing issues:** [GitHub Issues](https://github.com/jra3/mulm/issues)
2. **Gather information:**
   - Error messages (full stack trace)
   - Steps to reproduce
   - Environment (dev/production)
   - Logs
3. **File new issue:** Include all gathered information

---

**Last Updated: November 2025
