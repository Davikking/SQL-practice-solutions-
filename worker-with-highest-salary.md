# Worker with highest salary

**Difficulty:** Easy  
**Source:** https://platform.stratascratch.com/coding/10353-workers-with-the-highest-salaries?code_type=1  
**Tables:** worker, title  
**Date:** 6/8/2026

---

## 01 — What do I want back? (SELECT)

best_paid_title

## 02 — Where does the data live? (FROM / JOIN)

worker, title

## 03 — What limits the data? (WHERE)

the highest salary of a worker type

## 04 — Does the data need grouping? (GROUP BY)

yes by worker title

## 05 — Duplicates or ordering? (DISTINCT / ORDER BY)

we want only the highest paid workers for each category

---

## SQL draft

```sql
SELECT worker_title, max(salary)
FROM title join worker on (worker_id = worker_ref_id)
GROUP BY worker_title
# this gives me the worker_title like i want it but I don't want the salary row there only the worker title - turns out i miss read the question I just wanted the singular official worker with the highest salary 
first attempt 
SELECT worker_title
FROM title join worker on (worker_ref_id = worker_id) 
WHERE salary = (select max(salary)FROM title join worker on (worker_ref_id = worker_id)  )
this looked gross so I tried to optimize 
SELECT worker_title
FROM title join worker on (worker_ref_id = worker_id) 
WHERE salary = (SELECT MAX(salary) FROM worker WHERE worker_id IN (select worker_ref_id from title))
optimal solution with only one join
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
I miss read the question and grabbed all the top titles instead of the singular best official paying title

**Key insight:**  
the key insight was seeing i needed the max salary. once you notice you need a max salary in the where clause and how to find that it becomes pretty simple.

**Pattern to remember:**  
when you see a word problem using the patter find x with y generally x is going to be your select and your y is your where clause
