# Species Names System

This guide explains how the Mulm platform manages species names, synonyms, and the canonical naming system for fish, plants, and corals.

## Overview

The species names system solves a critical problem in aquarium taxonomy: **the same species often has multiple names**.

**Challenges addressed:**
- 🐟 Multiple common names (e.g., "Guppy", "Fancy Guppy", "Millions Fish")
- 🔬 Multiple scientific names (synonyms, reclassifications, misspellings)
- 📚 Need for standardized reference (canonical names)
- 🔍 Search must find species regardless of name variant used
- 📊 Statistics should group all variants together

**Solution:** Two-table design with **canonical names** and **name synonyms**.

---

## Table of Contents

1. [Database Structure](#database-structure)
2. [How It Works](#how-it-works)
3. [Canonical Names](#canonical-names)
4. [Name Synonyms](#name-synonyms)
5. [Linking Submissions](#linking-submissions)
6. [Search Functionality](#search-functionality)
7. [Species Explorer](#species-explorer)
8. [Examples](#examples)
9. [Admin Workflows](#admin-workflows)

---

## Database Structure

### Two-Table Design

```mermaid
erDiagram
    species_name_group ||--o{ species_name : "has many variants"
    species_name ||--o{ submissions : "used in"

    species_name_group {
        INTEGER group_id PK
        TEXT program_class
        TEXT canonical_genus
        TEXT canonical_species_name
    }

    species_name {
        INTEGER name_id PK
        INTEGER group_id FK
        TEXT common_name
        TEXT scientific_name
    }

    submissions {
        INTEGER id PK
        INTEGER species_name_id FK
        TEXT species_common_name
        TEXT species_latin_name
    }
```

### species_name_group Table

**Stores canonical (standardized) species names:**

```sql
CREATE TABLE species_name_group (
  group_id INTEGER PRIMARY KEY AUTOINCREMENT,
  program_class TEXT NOT NULL,           -- 'Fish', 'Plant', 'Coral'
  canonical_genus TEXT NOT NULL,         -- Standardized genus
  canonical_species_name TEXT NOT NULL,  -- Standardized species
  UNIQUE (canonical_genus, canonical_species_name)
);
```

**Each group represents ONE biological species.**

**Example rows:**

| group_id | program_class | canonical_genus | canonical_species_name |
|----------|---------------|-----------------|------------------------|
| 1 | Fish | Poecilia | reticulata |
| 2 | Fish | Corydoras | aeneus |
| 3 | Plant | Cryptocoryne | wendtii |

### species_name Table

**Stores name variants (synonyms) for each species group:**

```sql
CREATE TABLE species_name (
  name_id INTEGER PRIMARY KEY AUTOINCREMENT,
  group_id INTEGER NOT NULL REFERENCES species_name_group(group_id) ON DELETE CASCADE,
  common_name TEXT NOT NULL,
  scientific_name TEXT NOT NULL,
  UNIQUE (common_name, scientific_name)
);
```

**Each row represents ONE name variant.**

**Example rows:**

| name_id | group_id | common_name | scientific_name |
|---------|----------|-------------|-----------------|
| 1 | 1 | Guppy | Poecilia reticulata |
| 2 | 1 | Fancy Guppy | Poecilia reticulata |
| 3 | 1 | Millions Fish | Poecilia reticulata |
| 4 | 2 | Bronze Cory | Corydoras aeneus |
| 5 | 2 | Bronze Corydoras | Corydoras aeneus |

**All three "Guppy" variants point to same `group_id=1`** (same species).

---

## How It Works

### Concept: Species Group

A **species group** represents a single biological species with its canonical (standardized) scientific name.

**Think of it as:**
- The "true" scientific name according to current taxonomy
- The standardized reference all other names point to
- Immutable identifier (group_id never changes)

**Example:**

```
Species Group #1:
  Canonical: Poecilia reticulata
  Program: Fish
```

### Concept: Name Synonym

A **name synonym** is any common or scientific name that refers to the species group.

**Types of synonyms:**
- **Common name variants:** "Guppy", "Fancy Guppy", "Millions Fish"
- **Scientific synonyms:** Historical names, reclassifications
- **Misspellings:** Common misspellings that users might search for
- **Trade names:** Commercial names used in hobby

**Example:**

```
Name Synonym #1:
  name_id: 1
  group_id: 1  →  Poecilia reticulata
  common_name: "Guppy"
  scientific_name: "Poecilia reticulata"

Name Synonym #2:
  name_id: 2
  group_id: 1  →  Poecilia reticulata
  common_name: "Fancy Guppy"
  scientific_name: "Poecilia reticulata"
```

**Both synonyms point to the same species group!**

---

## Canonical Names

### What is a Canonical Name?

The **canonical name** is the standardized, authoritative scientific name for a species according to current taxonomy.

**Components:**
- **Canonical Genus:** e.g., "Poecilia"
- **Canonical Species:** e.g., "reticulata"
- **Full Canonical Name:** "Poecilia reticulata"

### Why Canonical Names?

**Problem without canonical names:**

```
Member A submits: "Guppy (Poecilia reticulata)"
Member B submits: "Fancy Guppy (Poecilia reticulata)"
Member C submits: "Guppy (Lebistes reticulatus)"  ← Old scientific name

Question: How many unique species were bred?
Answer without canonical: 3 (wrong!)
Answer with canonical: 1 (correct!)
```

**With canonical names:**
1. Admin approves Member A's submission
2. Admin enters canonical name: Poecilia reticulata
3. System creates species_name_group (or uses existing)
4. System creates species_name linking "Guppy" to the canonical group
5. Future submissions link to same group regardless of name variant

### Setting Canonical Names

**During submission approval:**

```
Admin Approval Form:
┌─────────────────────────────────────────┐
│ Submission: "Guppy (Poecilia reticulata)" │
│                                         │
│ Canonical Genus: [Poecilia          ]  │
│ Canonical Species: [reticulata       ]  │
│                                         │
│ [Approve Submission]                    │
└─────────────────────────────────────────┘
```

**What happens:**

```typescript
// src/db/species.ts - recordName()

// 1. Insert or get species_name_group
INSERT INTO species_name_group (program_class, canonical_genus, canonical_species_name)
VALUES ('Fish', 'Poecilia', 'reticulata')
ON CONFLICT (canonical_genus, canonical_species_name)
DO UPDATE SET group_id = group_id  -- Already exists, just return ID
RETURNING group_id;

// Returns: group_id = 1

// 2. Insert species_name variant
INSERT INTO species_name (group_id, common_name, scientific_name)
VALUES (1, 'Guppy', 'Poecilia reticulata')
ON CONFLICT (common_name, scientific_name)
DO UPDATE SET group_id = group_id;  -- Already exists, no-op

// 3. Link submission to name variant
UPDATE submissions
SET species_name_id = 1  -- Links to the specific name_id
WHERE id = 123;
```

**Result:** Submission is now linked to the canonical species group through the name variant.

---

## Name Synonyms

### How Synonyms Are Created

**Automatically during approval:**
- Admin approves submission with common name "Guppy" and scientific "Poecilia reticulata"
- Admin enters canonical name: Poecilia reticulata
- System creates species_name entry linking these names to the canonical group

**Multiple approvals create synonym collection:**

```
Approval 1: "Guppy" (Poecilia reticulata) → Creates group_id=1, name_id=1
Approval 2: "Fancy Guppy" (Poecilia reticulata) → Reuses group_id=1, creates name_id=2
Approval 3: "Guppy" (Lebistes reticulatus) → Reuses group_id=1, creates name_id=3
```

**Result in database:**

```sql
-- species_name_group
group_id | program_class | canonical_genus | canonical_species_name
1        | Fish          | Poecilia        | reticulata

-- species_name
name_id | group_id | common_name  | scientific_name
1       | 1        | Guppy        | Poecilia reticulata
2       | 1        | Fancy Guppy  | Poecilia reticulata
3       | 1        | Guppy        | Lebistes reticulatus
```

### Synonym Benefits

**Search finds all variants:**

```sql
-- User searches "fancy guppy"
SELECT * FROM species_name WHERE LOWER(common_name) LIKE '%fancy guppy%';
-- Returns: name_id=2, group_id=1

-- Then can get all other synonyms:
SELECT * FROM species_name WHERE group_id = 1;
-- Returns all 3 name variants
```

**Statistics group correctly:**

```sql
-- How many times was Poecilia reticulata bred?
SELECT COUNT(*)
FROM submissions s
JOIN species_name sn ON s.species_name_id = sn.name_id
WHERE sn.group_id = 1  -- All variants counted
  AND s.approved_on IS NOT NULL;

-- Result: 156 total (across all name variants)
```

---

## Linking Submissions

### Foreign Key Relationship

```
submissions.species_name_id → species_name.name_id → species_name_group.group_id
```

**Why link to name_id (not group_id)?**

**Preserves historical accuracy:**
- Submission records exactly what member wrote
- If member wrote "Fancy Guppy", that's preserved
- But we also know it's Poecilia reticulata (via group)

**Example:**

```sql
-- Submission record
id: 123
member_id: 5
species_common_name: "Fancy Guppy"
species_latin_name: "Poecilia reticulata"
species_name_id: 2  →  name_id=2 (Fancy Guppy variant)

-- Can find canonical name:
SELECT sng.canonical_genus, sng.canonical_species_name
FROM submissions s
JOIN species_name sn ON s.species_name_id = sn.name_id
JOIN species_name_group sng ON sn.group_id = sng.group_id
WHERE s.id = 123;

-- Result: Poecilia reticulata
```

### Backwards Compatibility

**Old submissions (before species catalog):**
- `species_name_id` is NULL
- `species_common_name` and `species_latin_name` still stored as text
- Can still display submission
- When approved, admin links to species catalog

**Gradual migration:**
- Old submissions aren't broken
- New approvals link to catalog
- Eventually all approved submissions will be linked

---

## Search Functionality

### Typeahead Search

**Used in submission forms for autocomplete:**

```typescript
// Search query: "gupp"
const results = await searchSpeciesTypeahead('gupp', {}, 10);

// Returns individual name variants (not grouped):
[
  {
    name_id: 1,
    group_id: 1,
    common_name: "Guppy",
    scientific_name: "Poecilia reticulata",
    canonical_genus: "Poecilia",
    canonical_species_name: "reticulata",
    program_class: "Fish"
  },
  {
    name_id: 2,
    group_id: 1,
    common_name: "Fancy Guppy",
    scientific_name: "Poecilia reticulata",
    canonical_genus: "Poecilia",
    canonical_species_name: "reticulata",
    program_class: "Fish"
  }
]
```

**Search logic:**

```sql
SELECT
  sn.name_id,
  sn.group_id,
  sn.common_name,
  sn.scientific_name,
  sng.canonical_genus,
  sng.canonical_species_name,
  sng.program_class
FROM species_name sn
JOIN species_name_group sng ON sn.group_id = sng.group_id
WHERE LOWER(sn.common_name) LIKE '%gupp%'
   OR LOWER(sn.scientific_name) LIKE '%gupp%'
ORDER BY sn.common_name
LIMIT 10;
```

**User selects from dropdown:**
- Dropdown shows: "Guppy (Poecilia reticulata)"
- Form stores: `name_id: 1`
- Submission links to this specific name variant

### Species Explorer Search

**Used in /species page for browsing catalog:**

```typescript
// Returns grouped results with statistics
const results = await getSpeciesForExplorer({
  search: 'guppy',
  species_type: 'Fish'
});

// Returns one row per species (grouped):
[
  {
    group_id: 1,
    canonical_genus: "Poecilia",
    canonical_species_name: "reticulata",
    program_class: "Fish",
    total_breeds: 156,        // Total approved submissions
    total_breeders: 23,       // Unique members who bred it
    common_names: "Guppy,Fancy Guppy,Millions Fish",  // All variants
    scientific_names: "Poecilia reticulata,Lebistes reticulatus",  // All variants
    latest_breed_date: "2025-10-07"
  }
]
```

**Search logic:**

```sql
SELECT
  sng.group_id,
  sng.canonical_genus,
  sng.canonical_species_name,
  sng.program_class,
  COUNT(DISTINCT s.id) as total_breeds,
  COUNT(DISTINCT s.member_id) as total_breeders,
  GROUP_CONCAT(DISTINCT sn.common_name) as common_names,
  GROUP_CONCAT(DISTINCT sn.scientific_name) as scientific_names,
  MAX(s.approved_on) as latest_breed_date
FROM species_name_group sng
LEFT JOIN species_name sn ON sng.group_id = sn.group_id
LEFT JOIN submissions s ON s.species_name_id = sn.name_id
WHERE LOWER(sn.common_name) LIKE '%guppy%'
   OR LOWER(sn.scientific_name) LIKE '%guppy%'
GROUP BY sng.group_id
HAVING total_breeds > 0
ORDER BY total_breeds DESC;
```

**Shows species once, with all names listed.**

---

## Canonical Names

### Purpose

Canonical names provide:
1. **Single source of truth** - One authoritative scientific name
2. **Grouping key** - All variants roll up to canonical
3. **Stability** - group_id never changes, even if taxonomy changes
4. **Accuracy** - Based on current scientific consensus

### Format

**Standard binomial nomenclature:**

```
Genus species

Examples:
- Poecilia reticulata
- Corydoras aeneus
- Cryptocoryne wendtii
```

**NOT trinomial (no subspecies):**

```
❌ Poecilia reticulata var. guppy
✅ Poecilia reticulata
```

**Why no subspecies?**
- Simplifies grouping
- Most aquarium trade doesn't distinguish subspecies
- Can add subspecies support later if needed

### Choosing Canonical Names

**Admin guidelines:**

1. **Use current taxonomy** - Check FishBase, WoRMS, IPNI
2. **Use accepted name** - Not synonym or obsolete name
3. **Use most recent** - If recently reclassified, use new name
4. **Be consistent** - Once set, don't change unless taxonomy changes

**Helpful resources:**
- **Fish:** [FishBase](https://www.fishbase.org/)
- **Plants:** [IPNI](https://www.ipni.org/), [The Plant List](http://www.theplantlist.org/)
- **Corals:** [WoRMS](https://www.marinespecies.org/)

### Canonical Name Changes

**What if taxonomy changes?**

**Example:** *Corydoras aeneus* reclassified to *Corydoras venezuelanus*

**Option 1: Update canonical name**
```sql
UPDATE species_name_group
SET canonical_species_name = 'venezuelanus'
WHERE group_id = 2;
```

**Pros:**
- ✅ Stays current with taxonomy
- ✅ group_id stays the same (submissions unaffected)
- ✅ All synonyms still linked correctly

**Cons:**
- ❌ Historical record shows new name (not what was accepted when approved)

**Option 2: Create new group, merge old**
```sql
-- Create new group
INSERT INTO species_name_group (program_class, canonical_genus, canonical_species_name)
VALUES ('Fish', 'Corydoras', 'venezuelanus');

-- Merge old group into new (updates all species_name records)
-- Uses mergeSpecies() function
```

**Pros:**
- ✅ Preserves historical canonical name
- ✅ Groups combined correctly

**Cons:**
- ❌ More complex
- ❌ Old group_id becomes defunct

**Recommendation:** Option 1 (update canonical), simpler and group_id is stable.

---

## Name Synonyms

### Types of Synonyms

**1. Common Name Variants**

Different common names for the same species:

```
Species: Poecilia reticulata
Synonyms:
  - Guppy (most common)
  - Fancy Guppy (aquarium trade)
  - Millions Fish (historical)
  - Rainbow Fish (regional, confusing!)
```

**2. Scientific Name Synonyms**

Historical or reclassified scientific names:

```
Species: Poecilia reticulata
Synonyms:
  - Poecilia reticulata (current accepted name)
  - Lebistes reticulatus (obsolete synonym)
  - Acanthophacelus guppii (historical)
```

**3. Misspellings**

Common misspellings to improve search:

```
Species: Corydoras aeneus
Synonyms:
  - Corydoras aeneus (correct)
  - Corydorus aeneus (common misspelling - note 'u' vs 'y')
  - Corydoras aeneas (common misspelling)
```

**4. Trade Names**

Commercial names used in hobby:

```
Species: Pterophyllum scalare
Synonyms:
  - Angelfish (standard common name)
  - Freshwater Angelfish (to distinguish from marine)
  - Silver Angelfish (color variant, but same species)
```

### Adding Synonyms

**Automatically during approval:**
- Each unique (common_name, scientific_name) pair creates a synonym
- If pair already exists, reused (ON CONFLICT)
- Multiple members can use same names → same synonym record

**Manual addition (admin function, future):**
```sql
INSERT INTO species_name (group_id, common_name, scientific_name)
VALUES (1, 'Millions Fish', 'Poecilia reticulata');
```

---

## Linking Submissions

### Submission → Species Link

**Submissions store three pieces:**

```sql
-- submissions table
species_common_name: "Guppy"           -- What member entered
species_latin_name: "Poecilia reticulata"  -- What member entered
species_name_id: 1                     -- Link to species_name (set during approval)
```

**Why all three fields?**

1. **Preserve user input** - Historical record of what was submitted
2. **Display accuracy** - Show exactly what member wrote
3. **Canonical lookup** - species_name_id links to canonical group

**Timeline:**

```
1. Member submits:
   species_common_name: "Fancy Guppy"
   species_latin_name: "Poecilia reticulata"
   species_name_id: NULL  ← Not yet linked

2. Admin approves:
   - Enters canonical: Poecilia reticulata
   - System creates/finds group_id=1
   - System creates/finds name_id=2 (Fancy Guppy, Poecilia reticulata)

3. System updates:
   species_name_id: 2  ← Now linked

4. Can now query:
   - What's the canonical name? → Poecilia reticulata
   - All other names for this species? → Guppy, Fancy Guppy, Millions Fish
   - All submissions of this species? → Query by group_id=1
```

---

## Species Explorer

### Viewing Species Groups

**URL:** `/species/:groupId`

**Shows:**
- Canonical scientific name
- Program classification
- All common name variants
- All scientific name variants
- Members who bred this species
- Total breeds and breeders

**Example display:**

```
┌─────────────────────────────────────────────────────┐
│ Poecilia reticulata                                 │
│ Classification: Livebearers (Fish)                  │
│                                                     │
│ Common Names:                                       │
│  • Guppy                                           │
│  • Fancy Guppy                                     │
│  • Millions Fish                                   │
│                                                     │
│ Scientific Names:                                   │
│  • Poecilia reticulata (accepted)                  │
│  • Lebistes reticulatus (synonym)                  │
│                                                     │
│ Bred by 23 members (156 total submissions)         │
│                                                     │
│ Recent Breeders:                                    │
│  • John Doe - 5 breeds, latest: Oct 2025          │
│  • Jane Smith - 3 breeds, latest: Sep 2025        │
│  ...                                               │
└─────────────────────────────────────────────────────┘
```

**Implementation:**

```typescript
// src/db/species.ts - getSpeciesDetail()

const detail = await getSpeciesDetail(groupId);

// Returns:
{
  group_id: 1,
  program_class: "Fish",
  canonical_genus: "Poecilia",
  canonical_species_name: "reticulata",
  synonyms: [
    { name_id: 1, common_name: "Guppy", scientific_name: "Poecilia reticulata" },
    { name_id: 2, common_name: "Fancy Guppy", scientific_name: "Poecilia reticulata" },
    { name_id: 3, common_name: "Guppy", scientific_name: "Lebistes reticulatus" }
  ]
}
```

---

## Examples

### Example 1: Guppy (Simple Case)

**Species:** Guppy (*Poecilia reticulata*)

**Canonical Name:**
```
canonical_genus: Poecilia
canonical_species_name: reticulata
```

**Name Variants:**

| name_id | common_name | scientific_name |
|---------|-------------|-----------------|
| 1 | Guppy | Poecilia reticulata |
| 2 | Fancy Guppy | Poecilia reticulata |

**Submissions:**
- Member A: "Guppy" (Poecilia reticulata) → name_id=1
- Member B: "Fancy Guppy" (Poecilia reticulata) → name_id=2
- Both count toward Poecilia reticulata statistics

### Example 2: Corydoras (Reclassification)

**Species:** Bronze Cory (historically *Corydoras aeneus*, some populations now *Corydoras venezuelanus*)

**Canonical Name:**
```
canonical_genus: Corydoras
canonical_species_name: aeneus  ← Admin uses accepted name at time of approval
```

**Name Variants:**

| name_id | common_name | scientific_name |
|---------|-------------|-----------------|
| 10 | Bronze Cory | Corydoras aeneus |
| 11 | Bronze Corydoras | Corydoras aeneus |
| 12 | Bronze Cory | Corydoras venezuelanus |

**Why separate name_id for same common name?**
- Different scientific names (aeneus vs venezuelanus)
- UNIQUE constraint on (common_name, scientific_name)
- Allows tracking which name member used

### Example 3: Multiple Common Names

**Species:** *Pterophyllum scalare*

**Canonical Name:**
```
canonical_genus: Pterophyllum
canonical_species_name: scalare
```

**Name Variants:**

| name_id | common_name | scientific_name |
|---------|-------------|-----------------|
| 20 | Angelfish | Pterophyllum scalare |
| 21 | Freshwater Angelfish | Pterophyllum scalare |
| 22 | Silver Angelfish | Pterophyllum scalare |
| 23 | Common Angelfish | Pterophyllum scalare |

**Search "angel":**
- Finds all 4 variants
- All group to same species (group_id)
- Explorer shows total breeds across all variants

---

## Admin Workflows

### Approving First Submission of Species

**Scenario:** First time anyone in club bred Poecilia reticulata

**Steps:**

1. Admin reviews submission:
   ```
   Species: "Guppy (Poecilia reticulata)"
   ```

2. Admin enters canonical name:
   ```
   Canonical Genus: Poecilia
   Canonical Species: reticulata
   ```

3. System creates:
   ```sql
   -- New species_name_group
   INSERT INTO species_name_group (program_class, canonical_genus, canonical_species_name)
   VALUES ('Fish', 'Poecilia', 'reticulata')
   RETURNING group_id;  -- Returns 1

   -- New species_name
   INSERT INTO species_name (group_id, common_name, scientific_name)
   VALUES (1, 'Guppy', 'Poecilia reticulata')
   RETURNING name_id;  -- Returns 1

   -- Link submission
   UPDATE submissions SET species_name_id = 1 WHERE id = 123;
   ```

4. Species now in catalog, searchable

### Approving Second Submission (Different Name)

**Scenario:** Member submits "Fancy Guppy (Poecilia reticulata)"

**Steps:**

1. Admin reviews, recognizes same species

2. Admin enters **same canonical name:**
   ```
   Canonical Genus: Poecilia
   Canonical Species: reticulata
   ```

3. System:
   ```sql
   -- Try to insert species_name_group (will conflict)
   INSERT INTO species_name_group (program_class, canonical_genus, canonical_species_name)
   VALUES ('Fish', 'Poecilia', 'reticulata')
   ON CONFLICT (canonical_genus, canonical_species_name)
   DO UPDATE SET group_id = group_id  -- No-op, just returns existing group_id
   RETURNING group_id;  -- Returns 1 (existing group)

   -- Insert new name variant
   INSERT INTO species_name (group_id, common_name, scientific_name)
   VALUES (1, 'Fancy Guppy', 'Poecilia reticulata')
   RETURNING name_id;  -- Returns 2 (new variant)

   -- Link submission
   UPDATE submissions SET species_name_id = 2 WHERE id = 124;
   ```

4. New synonym added to existing species group

### Handling Misspellings

**Scenario:** Member submits "Corydorus aeneus" (misspelled genus)

**Option 1: Accept misspelling as variant**
```
Canonical Genus: Corydoras  ← Correct spelling
Canonical Species: aeneus

System creates:
  name_id: 50
  group_id: 10  ← Links to Corydoras aeneus group
  common_name: "Bronze Cory"
  scientific_name: "Corydorus aeneus"  ← Member's spelling preserved
```

**Benefits:**
- Future searches for "Corydorus" will find it
- Common misspelling becomes searchable
- Correct canonical name is used

**Option 2: Correct during approval**
```
Admin edits submission before approving:
  species_latin_name: "Corydoras aeneus"  ← Fixed

Then approves with correct canonical name
```

**Recommendation:** Option 1 (accept as variant) for better search coverage.

---

## Advanced Features

### Merging Species Groups

**Scenario:** Two groups created for same species (admin mistake)

```sql
-- group_id=1: Poecilia reticulata (correct)
-- group_id=5: Lebistes reticulatus (should be merged into group 1)
```

**Merge function:**

```typescript
await mergeSpecies(
  1,  // canonicalGroupId (keep this one)
  5   // defunctGroupId (merge into canonical)
);

// Updates all species_name records:
UPDATE species_name SET group_id = 1 WHERE group_id = 5;

// Deletes defunct group:
DELETE FROM species_name_group WHERE group_id = 5;

// Result: All name variants now point to group_id=1
```

**When to use:**
- Admin created duplicate groups
- Discovered two groups represent same species
- Taxonomy consolidation

### Species Statistics

**Count how many times species was bred:**

```sql
SELECT
  sng.canonical_genus,
  sng.canonical_species_name,
  COUNT(DISTINCT s.id) as total_submissions,
  COUNT(DISTINCT s.member_id) as unique_breeders
FROM species_name_group sng
LEFT JOIN species_name sn ON sng.group_id = sn.group_id
LEFT JOIN submissions s ON s.species_name_id = sn.name_id AND s.approved_on IS NOT NULL
WHERE sng.group_id = 1
GROUP BY sng.group_id;
```

**List all members who bred species:**

```sql
SELECT DISTINCT
  m.display_name,
  COUNT(s.id) as breed_count
FROM members m
JOIN submissions s ON m.id = s.member_id
JOIN species_name sn ON s.species_name_id = sn.name_id
WHERE sn.group_id = 1
  AND s.approved_on IS NOT NULL
GROUP BY m.id
ORDER BY breed_count DESC;
```

---

## Query Patterns

### Find Species by Name (Any Variant)

```sql
SELECT DISTINCT sng.*
FROM species_name_group sng
JOIN species_name sn ON sng.group_id = sn.group_id
WHERE LOWER(sn.common_name) LIKE '%guppy%'
   OR LOWER(sn.scientific_name) LIKE '%guppy%';
```

### Get All Synonyms for Species

```sql
SELECT common_name, scientific_name
FROM species_name
WHERE group_id = 1
ORDER BY common_name;
```

### Find Canonical Name from Submission

```sql
SELECT
  sng.canonical_genus,
  sng.canonical_species_name
FROM submissions s
JOIN species_name sn ON s.species_name_id = sn.name_id
JOIN species_name_group sng ON sn.group_id = sng.group_id
WHERE s.id = 123;
```

### Find All Submissions for Species (Any Name)

```sql
SELECT s.*
FROM submissions s
JOIN species_name sn ON s.species_name_id = sn.name_id
WHERE sn.group_id = 1  -- All variants included
  AND s.approved_on IS NOT NULL
ORDER BY s.approved_on DESC;
```

---

## Best Practices

### For Admins

✅ **DO:**
- Use authoritative taxonomy sources for canonical names
- Accept common misspellings as synonyms (improves search)
- Be consistent with canonical naming
- Check if species group already exists before approving

❌ **DON'T:**
- Create duplicate species groups
- Use vernacular names as canonical (use scientific)
- Change canonical names without good reason
- Delete species groups (breaks foreign keys)

### For Developers

✅ **DO:**
- Always join through species_name to species_name_group
- Use group_id for grouping statistics
- Use name_id for individual name variant lookups
- Include both common and scientific names in search

❌ **DON'T:**
- Query species_name_group alone (missing synonyms)
- Assume one species = one name (use joins)
- Hard-code species names in queries
- Delete species_name records (breaks submission links)

---

## Related Documentation

- [Database Schema](./Database-Schema) - Complete schema with ER diagrams
- [Migration Guide](./Migration-Guide) - Migration 003 that created this system
- [API Documentation](./API-Documentation) - Species search API
- [Admin User Guide](./Admin-User-Guide) - Approving submissions with canonical names

---

**Last Updated:** October 2025
