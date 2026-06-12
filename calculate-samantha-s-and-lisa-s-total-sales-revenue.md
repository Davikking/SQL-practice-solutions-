# Calculate Samantha's and Lisa's total sales revenue

**Difficulty:** Easy  
**Source:** https://platform.stratascratch.com/coding/10127-calculate-samanthas-and-lisas-total-sales-revenue?code_type=1  
**Tables:** sales_performance  
**Date:** 6/11/2026

---

## 01 — What do I want back? (SELECT)

total sales revenue of lisa and samantha

## 02 — Where does the data live? (FROM / JOIN)

sales_performance

## 03 — What limits the data? (WHERE)

need to filter by lisa and samantha

## 04 — Does the data need grouping? (GROUP BY)

nope just a sum

## 05 — Duplicates or ordering? (DISTINCT / ORDER BY)

no

---

## SQL draft

```sql
select sum(sales_revenue)
from sales_performance
where salesperson in ('Lisa', 'Samantha')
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
Nothing did it on first try

**Key insight:**  
—

**Pattern to remember:**  
—
