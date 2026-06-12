# Wine varieties tasted by 'Roger Voss'

**Difficulty:** Easy  
**Source:** https://platform.stratascratch.com/coding/10024-wine-varieties-tasted-by-roger-voss?code_type=1  
**Tables:** winemag_p2  
**Date:** 6/11/2026

---

## 01 — What do I want back? (SELECT)

all verieties tested by roger voss that were in region 1

## 02 — Where does the data live? (FROM / JOIN)

winemag_p2

## 03 — What limits the data? (WHERE)

I need to look in the table for roger voss and where region 1 isnt blank

## 04 — Does the data need grouping? (GROUP BY)

no

## 05 — Duplicates or ordering? (DISTINCT / ORDER BY)

we need all distinct wines

---

## SQL draft

```sql
SELECT distinct variety
FROM winemag_p2
WHERE taster_name = 'Roger Voss' and region_1 <> ''
```

---

## Self-review checklist

- [x] Am I selecting the right columns?
- [x] Have I joined all necessary tables correctly?
- [x] Does my WHERE filter to exactly what the question asks?
- [x] If I used GROUP BY — is every SELECT column either grouped or aggregated?
- [x] Could this produce duplicate rows? Do I need DISTINCT?
- [x] Is the ordering correct (ASC vs DESC)?
- [x] Have I aliased tables clearly when joining the same table twice?
- [x] Would this break on edge cases (NULLs, duplicates, multiple matches)?

---

## Notes & learnings

**What did I get wrong first?**  
I forgot that we may have dups and then added distinct when i noticed we had the dups

**Key insight:**  
filtering by name and region

**Pattern to remember:**  
—
