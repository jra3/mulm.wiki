# External Data Sources Integration

The BAP platform integrates with multiple authoritative biodiversity databases to automatically enrich species records with external links, images, distribution maps, and taxonomic information.

**Quick Stats:**
- 🌐 **3 integrated data sources** (Wikipedia/Wikidata, GBIF, FishBase)
- 📊 **138 external reference links** across all species
- 🖼️ **173 specimen images** from authoritative sources
- ✅ **77 successfully synced species** with submissions
- 🌍 **All species types covered** (Fish, Corals, Inverts, Plants)

---

## 📚 Table of Contents

- [Overview](#overview)
- [Integrated Data Sources](#integrated-data-sources)
  - [Wikipedia/Wikidata](#wikipediawikidata)
  - [GBIF](#gbif-global-biodiversity-information-facility)
  - [FishBase](#fishbase)
- [Database Schema](#database-schema)
- [Sync Scripts](#sync-scripts)
- [Usage](#usage)
- [Coverage Statistics](#coverage-statistics)
- [Troubleshooting](#troubleshooting)

---

## Overview

### Why External Data Integration?

External data sources provide:
- **Credibility**: Links to authoritative scientific databases
- **Visual Content**: High-quality specimen photographs
- **Educational Value**: Distribution maps, habitat info, conservation status
- **Verification**: Cross-reference species identifications
- **Discovery**: Members can learn more about species they're breeding

### Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     Species Name Group                       │
│                    (Canonical Species)                       │
└────────────┬────────────────────────────────────────────────┘
             │
             ├──► species_external_references
             │    (Wikipedia, Wikidata, GBIF, FishBase URLs)
             │
             └──► species_images
                  (Photos from all sources)
```

Each species group can have:
- Multiple external reference URLs (displayed as clickable links)
- Multiple images (displayed in galleries)
- Sync logs tracking when data was last updated

---

## Integrated Data Sources

### Wikipedia/Wikidata

**Coverage:** All species types (Fish, Corals, Inverts, Plants)
**API:** Wikidata SPARQL + Wikipedia REST API
**Authentication:** None required

#### What We Extract

1. **Wikidata Entity URL** - Structured taxonomic data
   - Example: `https://www.wikidata.org/wiki/Q178202`

2. **Wikipedia Article URLs** - Encyclopedia articles
   - Example: `https://en.wikipedia.org/wiki/Guppy`
   - Currently extracts English articles (can be extended to multiple languages)

3. **Images** - High-quality, often CC-licensed photos
   - From Wikimedia Commons
   - Includes infobox images and gallery photos

#### Implementation Details

- **Client:** `src/integrations/wikipedia.ts`
- **Sync Script:** `scripts/sync-wikipedia-external-data.ts`
- **SPARQL Query:** Matches species by scientific name (`wdt:P225` property)
- **Rate Limiting:** 100ms between requests
- **Match Criteria:** Exact scientific name match

#### Statistics

- ✅ **36 species** synced successfully (68% success rate)
- 🔗 **70 reference links** added (Wikidata + Wikipedia)
- 🖼️ **92 images** from Wikimedia Commons
- 📈 **Coverage:** 27 Fish, 4 Corals, 3 Inverts, 2 Plants

---

### GBIF (Global Biodiversity Information Facility)

**Coverage:** All species types
**API:** GBIF REST API v1
**Authentication:** None required

#### What We Extract

1. **GBIF Species Page URL** - Comprehensive species profiles
   - Example: `https://www.gbif.org/species/2440951`
   - Includes taxonomy, synonyms, descriptions

2. **Occurrence Map URLs** - Geographic distribution
   - Static map images showing where species has been observed
   - Example: `https://api.gbif.org/v2/map/occurrence/density/0/0/0@1x.png?taxonKey=2440951`

3. **Specimen Images** - Photos from observations worldwide
   - User-contributed photos from iNaturalist, museum collections, etc.
   - High biodiversity coverage

#### Implementation Details

- **Client:** `src/integrations/gbif.ts`
- **Sync Script:** `scripts/sync-gbif-external-data.ts`
- **Matching:** Species name matching API with confidence scores
- **Rate Limiting:** 100ms between requests
- **Match Criteria:** Confidence ≥ 80%, match type not "NONE"

#### Confidence Scoring

GBIF provides confidence scores for species matches:
- **99%** - Exact match, high confidence
- **98%** - Very good match
- **94-97%** - Good match (genus-level or fuzzy)
- **< 94%** - Rejected (too uncertain)

#### Statistics

- ✅ **41 species** synced successfully (77% success rate)
- 🔗 **41 reference links** added (GBIF pages)
- 🖼️ **47 images** from global observations
- 📊 **Average confidence:** 98%
- 🎯 **Best coverage:** Corals (10 images per species for some), Inverts

---

### FishBase

**Coverage:** Fish only
**API:** Local DuckDB cache (Parquet files)
**Authentication:** None required

#### What We Extract

1. **FishBase Species Page URL**
   - Example: `https://www.fishbase.se/summary/3228`
   - Comprehensive fish-specific data

2. **Fish Images** - Multiple life stages
   - Preferred image (general)
   - Male/female specimens
   - Juvenile/larvae stages
   - Eggs

#### Implementation Details

- **Client:** Not API-based (uses local DuckDB cache)
- **Sync Script:** `scripts/sync-fishbase-external-data-duckdb.ts`
- **Data Source:** Parquet files in `scripts/fishbase/cache/`
- **Matching:** Direct SQL query on genus/species
- **Rate Limiting:** None (local data)

#### Why Not FishBase API?

The FishBase rOpenSci API (`https://fishbase.ropensci.org`) has SSL certificate issues. We use a local DuckDB cache of FishBase data instead, which:
- ✅ Is faster (no network calls)
- ✅ Is more reliable (no SSL issues)
- ✅ Provides same data quality
- ✅ Can be updated periodically

#### Statistics

- ✅ **27 species** synced successfully (75% success rate)
- 🔗 **27 reference links** added
- 🖼️ **~48 images** from FishBase
- 📊 **Average:** 1.8 images per species

---

## Database Schema

### species_external_references

Stores URLs to external species pages (Wikipedia, GBIF, FishBase, etc.)

```sql
CREATE TABLE species_external_references (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  group_id INTEGER NOT NULL,
  reference_url TEXT NOT NULL,
  display_order INTEGER NOT NULL DEFAULT 0,
  FOREIGN KEY (group_id) REFERENCES species_name_group(group_id) ON DELETE CASCADE,
  UNIQUE (group_id, reference_url)
);
```

**Fields:**
- `group_id` - Links to canonical species
- `reference_url` - Full URL to external resource
- `display_order` - Determines order of display (0 = first)

**Indexes:**
- Primary key on `id`
- Unique constraint on `(group_id, reference_url)` prevents duplicates

### species_images

Stores URLs to species images from all sources.

```sql
CREATE TABLE species_images (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  group_id INTEGER NOT NULL,
  image_url TEXT NOT NULL,
  display_order INTEGER NOT NULL DEFAULT 0,
  source TEXT,
  attribution TEXT,
  license TEXT,
  FOREIGN KEY (group_id) REFERENCES species_name_group(group_id) ON DELETE CASCADE,
  UNIQUE (group_id, image_url)
);
```

**Fields:**
- `group_id` - Links to canonical species
- `image_url` - Full URL to image (Wikimedia, GBIF, etc.)
- `display_order` - Display order
- `source` - Optional: Name of source database
- `attribution` - Optional: Photo credit
- `license` - Optional: License (e.g., "CC BY-SA 4.0")

### external_data_sync_log

Tracks sync operations for debugging and monitoring.

```sql
CREATE TABLE external_data_sync_log (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  group_id INTEGER NOT NULL,
  source TEXT NOT NULL,  -- 'wikipedia', 'gbif', 'fishbase'
  sync_date TEXT NOT NULL,
  status TEXT NOT NULL,  -- 'success', 'not_found', 'error'
  links_added INTEGER DEFAULT 0,
  images_added INTEGER DEFAULT 0,
  error_message TEXT,
  FOREIGN KEY (group_id) REFERENCES species_name_group(group_id) ON DELETE CASCADE
);
```

**Indexes:**
- `idx_external_sync_group` on `group_id`
- `idx_external_sync_source` on `source`
- `idx_external_sync_date` on `sync_date`

### species_name_group.last_external_sync

Timestamp field tracks when species was last synced:

```sql
ALTER TABLE species_name_group ADD COLUMN last_external_sync TEXT;
```

Used to avoid re-syncing recently updated species (default: 90 days).

---

## Sync Scripts

All sync scripts follow the same pattern and support the same CLI arguments.

### Common Arguments

```bash
# Dry-run (preview what would be synced, safe)
npm run script scripts/sync-<source>-external-data.ts

# Execute (actually modify database)
npm run script scripts/sync-<source>-external-data.ts -- --execute

# Limit to N species (for testing)
npm run script scripts/sync-<source>-external-data.ts -- --limit=10

# Sync specific species by ID
npm run script scripts/sync-<source>-external-data.ts -- --species-id=123

# Filter by species type
npm run script scripts/sync-<source>-external-data.ts -- --species-type=Coral

# Force re-sync (ignore last_external_sync timestamp)
npm run script scripts/sync-<source>-external-data.ts -- --force

# Custom database path
npm run script scripts/sync-<source>-external-data.ts -- --db=/path/to/db
```

### Available Scripts

1. **Wikipedia/Wikidata Sync**
   ```bash
   npm run script scripts/sync-wikipedia-external-data.ts -- --execute
   ```

2. **GBIF Sync**
   ```bash
   npm run script scripts/sync-gbif-external-data.ts -- --execute
   ```

3. **FishBase Sync** (DuckDB-based)
   ```bash
   npm run script scripts/sync-fishbase-external-data-duckdb.ts -- --execute
   ```

### Sync Behavior

**Default (no --force):**
- Only syncs species with approved submissions
- Skips species synced within last 90 days
- Prioritizes species by submission count (most popular first)

**With --force:**
- Re-syncs all species regardless of last sync date
- Adds new data without removing existing data
- Idempotent (safe to run multiple times)

**What Gets Synced:**
- Only **new** links/images are added
- Existing data is preserved
- No deletions occur
- Display order is maintained

---

## Usage

### Quick Start: Sync All Sources

```bash
# 1. Dry-run to preview (safe)
npm run script scripts/sync-wikipedia-external-data.ts
npm run script scripts/sync-gbif-external-data.ts
npm run script scripts/sync-fishbase-external-data-duckdb.ts

# 2. Execute if results look good
npm run script scripts/sync-wikipedia-external-data.ts -- --execute
npm run script scripts/sync-gbif-external-data.ts -- --execute
npm run script scripts/sync-fishbase-external-data-duckdb.ts -- --execute
```

### Common Workflows

#### Sync New Species

When new species are added to the database:

```bash
# Sync only species without any external data
npm run script scripts/sync-wikipedia-external-data.ts -- --execute
npm run script scripts/sync-gbif-external-data.ts -- --execute
```

#### Update Stale Data

Species synced >90 days ago will automatically be re-synced.

#### Test with Specific Species

```bash
# Dry-run for species ID 61 (Poecilia reticulata)
npm run script scripts/sync-wikipedia-external-data.ts -- --species-id=61

# Execute if results look good
npm run script scripts/sync-wikipedia-external-data.ts -- --species-id=61 --execute
```

#### Sync Only Corals

```bash
npm run script scripts/sync-wikipedia-external-data.ts -- --species-type=Coral --execute
npm run script scripts/sync-gbif-external-data.ts -- --species-type=Coral --execute
```

---

## Coverage Statistics

### Overall Coverage

| Metric | Count | Notes |
|--------|-------|-------|
| **Total External Links** | 138 | Wikipedia, Wikidata, GBIF, FishBase |
| **Total Images** | 173 | From all sources |
| **Species with Data** | 47 unique | Out of 53 with submissions |
| **Overall Success Rate** | 89% | At least one source matched |

### By Data Source

| Source | Species Synced | Links Added | Images Added | Success Rate |
|--------|---------------|-------------|--------------|--------------|
| **Wikipedia/Wikidata** | 36 | 70 | 92 | 68% |
| **GBIF** | 41 | 41 | 47 | 77% |
| **FishBase** | 27 | 27 | ~48 | 75% |

### By Species Type

| Type | Total with Submissions | Synced | Coverage |
|------|----------------------|--------|----------|
| **Fish** | 36 | 34 | 94% |
| **Corals** | 11 | 7 | 64% |
| **Inverts** | 3 | 3 | 100% |
| **Plants** | 3 | 3 | 100% |

### Best Image Coverage

Species with most images (across all sources):

| Species | Common Name | Type | Total Images | Sources |
|---------|-------------|------|--------------|---------|
| Caridina cantonensis | Crystal Red Shrimp | Invert | 13 | Wikipedia (3) + GBIF (10) |
| Discosoma coerulea | Blue Mushroom Coral | Coral | 13 | Wikipedia (3) + GBIF (10) |
| Discosoma ferrugata | Red Mushroom Coral | Coral | 13 | Wikipedia (3) + GBIF (10) |
| Poecilia reticulata | Guppy | Fish | 11 | FishBase (5) + Wikipedia (3) + GBIF (3) |
| Ancistrus cirrhosus | Bristlenose Pleco | Fish | 6 | FishBase (1) + Wikipedia (3) + GBIF (0) |

---

## Troubleshooting

### Species Not Found

**Symptoms:** Sync reports "Not found" for a species

**Common Causes:**

1. **Capitalization Issues**
   - Database: "Danio Kerri"
   - Should be: "Danio kerri"
   - Fix: Update canonical names to use proper capitalization

2. **Typos**
   - Database: "Poecillia Reticulata"
   - Should be: "Poecilia reticulata"
   - Fix: Correct scientific names

3. **Generic/Unidentified Species**
   - Example: "Ancistrus sp.", "Orange Leptostrea"
   - These species don't exist in databases (they're placeholders)
   - Fix: Identify to species level if possible

4. **Common Names Used**
   - Database stores common name instead of scientific name
   - Example: "Green rhodactis" instead of genus/species
   - Fix: Add proper scientific names

### Low Confidence Matches (GBIF)

**Symptoms:** GBIF reports low confidence (<80%) and skips species

**Solutions:**
- Check if scientific name is correct
- Verify species exists in GBIF database
- Try searching GBIF web interface manually: https://www.gbif.org/

### SSL Certificate Errors

**Symptoms:** Connection errors when syncing

**FishBase API:** Known issue - use local DuckDB sync instead
**Wikipedia/GBIF:** Should not occur (stable APIs)

If you encounter SSL errors:
```bash
# Test API connectivity
curl -I https://api.gbif.org/v1/species/match?name=Poecilia%20reticulata
curl -I https://query.wikidata.org/sparql
```

### No Species Found to Sync

**Symptoms:** "Found 0 species to process"

**Cause:** All species synced within last 90 days

**Solutions:**
```bash
# Force re-sync
npm run script scripts/sync-wikipedia-external-data.ts -- --execute --force

# Or sync specific species
npm run script scripts/sync-wikipedia-external-data.ts -- --execute --species-id=61
```

### Rate Limiting

**Symptoms:** Errors or timeouts from APIs

**Current Settings:**
- Wikipedia: 100ms between requests
- GBIF: 120ms between requests
- FishBase: N/A (local)

**If rate limited:**
- Increase delay in integration clients
- Run syncs during off-peak hours
- Sync in smaller batches using `--limit`

---

## Future Enhancements

### Planned Data Sources

1. **SeaLifeBase** - FishBase's sister project for marine species
   - Better coverage for corals and marine inverts
   - Can reuse FishBase code structure

2. **iNaturalist** - Community observations
   - Real-world photos from hobbyists
   - Geographic distribution data
   - Good for popular aquarium species

3. **WoRMS** - World Register of Marine Species
   - Authoritative taxonomy for marine species
   - Essential for coral identification

4. **Tropicos / World Flora Online** - Plant databases
   - Better coverage for aquatic plants
   - Taxonomic authority for HAP species

### Planned Features

1. **Image Downloading**
   - Download images to Cloudflare R2
   - Optimize and thumbnail
   - Add proper attribution metadata
   - Faster loading, better control

2. **Admin UI Enhancements**
   - Display external links on species detail pages
   - Image galleries
   - Occurrence maps
   - Manual sync triggers from admin panel

3. **Automated Sync Scheduling**
   - Cron job to sync weekly
   - Email reports of sync results
   - Alert on errors

4. **Data Quality Improvements**
   - Automatic capitalization fixes
   - Scientific name validation
   - Duplicate detection
   - Synonym matching

---

## Related Documentation

- [Database Schema](Database-Schema) - Complete database documentation
- [IUCN Red List Integration](IUCN-Red-List-Integration) - Conservation status integration
- [Species MCP Server Usage](Species-MCP-Server-Usage) - MCP tools for species management
- [Admin Species Management](Admin-Species-Management) - Admin guide for species

---

**Last Updated:** November 19, 2025
**Integration Version:** 1.0
**Maintainer:** Development Team
