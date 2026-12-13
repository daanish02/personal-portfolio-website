# Content Guide

All site content lives in `src/data/`. Edit the relevant JSON file, save, and the site rebuilds automatically on push to `main`.

---

## Entry format (experience, projects, credentials, voluntary work)

Every entry looks the same: header (title, org, date), one "Details" toggle, then bullets and optional links.

| Field | Rule |
|---|---|
| `bullets[]` | One sentence each, split into `what` / `how` / `why` (outcome). Parts render joined by spaces, so write consecutive clauses with their own punctuation. `how` and `why` optional. Never invent a metric. |
| `links[]` | Optional `{ "label", "url" }`, shown under the bullets. |
| `skills[]` | Projects only, kept in the file but not shown. |

---

## Experience - `src/data/experience.json`

Add new jobs at the **top** of the array. Most recent first.

```json
{
  "id": "exp-N",
  "title": "Your Role",
  "subtitle": "Company Name",
  "period": "Mon YYYY - Present",
  "bullets": [
    {
      "what": "Built X",
      "how": "using tools/approach,",
      "why": "cutting A from B to C."
    }
  ]
}
```

Each bullet is one sentence split into what / how / why (outcome). The three parts render joined by spaces, so write them as consecutive clauses with their own punctuation. `how` and `why` are optional; never invent a metric. Bullets show under each entry's "Details" toggle. No stack tags on experience.

---

## Projects - `src/data/projects.json`

**Always exactly 5 show on site** (code takes the first 5). The rest stay in the file as a bench.

- New project ready → add at position 1 (top of array)
- Remove or demote whatever falls off position 5
- Order by impact/impressiveness, not date

```json
{
  "id": "project-N",
  "title": "Short Name (3-5 words)",
  "period": "YYYY",
  "bullets": [{ "what": "Built X", "how": "using Y,", "why": "reaching Z." }],
  "links": [{ "label": "Code", "url": "https://github.com/..." }]
}
```

---

## Leadership - `src/data/student-activities.json`

Most recent / most senior first.

```json
{
  "id": "activity-N",
  "title": "Role Title",
  "organization": "Org Name",
  "period": "Mon YYYY - Mon YYYY",
  "bullets": [{ "what": "Led X", "how": "by doing Y,", "why": "improving Z." }],
  "links": []
}
```

---

## Credentials - `src/data/certifications.json`

```json
{
  "id": "cert-N",
  "title": "Certification Name",
  "issuer": "Issuing Body",
  "date": "YYYY",
  "bullets": [{ "what": "Completed X", "how": "covering Y,", "why": "with Z." }],
  "links": [{ "label": "Certificate", "url": "https://..." }]
}
```

---

## Education - `src/data/education.json`

Most recent first.

```json
{
  "degree": "Degree Name",
  "institution": "University, City",
  "period": "YYYY - YYYY",
  "gpa": "9.22 / 10"
}
```

---

## Skills - `src/data/skills.json`

Add/remove items in the `skills` array. Icons are fetched automatically from SimpleIcons via the skill name.

```json
{ "name": "ToolName" }
```

If the icon doesn't load correctly, add an explicit URL:
```json
{ "name": "ToolName", "icon": "https://cdn.simpleicons.org/toolname" }
```

---

## About / Intro - `src/data/about.json`

Edit `intro[0]` to change the lede paragraph. Update the bullets in `src/sections/Hero.tsx` directly (they're hardcoded since they're marketing copy, not structured data).

---

## Publications (future)

When you publish something:
1. Create `src/data/publications.json`
2. Add the type to `src/types/index.ts`
3. Add a section in `src/sections/UnifiedExperience.tsx` between Projects and Credentials
4. Add `<a href="#publications">Publications</a>` to `src/components/Header.tsx`
