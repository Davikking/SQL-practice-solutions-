# Average Salaries

**Difficulty:** Easy  
**Source:** https://platform.stratascratch.com/coding/9917-average-salaries?code_type=1  
**Tables:** employee  
**Date:** 6/11/2026

---

## 01 — What do I want back? (SELECT)

The employee salary compared to the avg salary of that department  in this form
department, first name, salary, avg_salary

## 02 — Where does the data live? (FROM / JOIN)

employee data table

## 03 — What limits the data? (WHERE)

the avg salary in the department

## 04 — Does the data need grouping? (GROUP BY)

yes by department

## 05 — Duplicates or ordering? (DISTINCT / ORDER BY)

no

---

## SQL draft

```sql
# starting with finding the avg salary which is pretty easy 
SELECT department, avg(salary) 
FROM employees
GROUP BY department
# the above gets me the average salary 
SELECT employee.department, employee.first_name, employee.salary, avg_salary
FROM employee join (select employee.department, avg(salary) as avg_salary from employee 
    group by department) as dpa on employee.department = dpa.department
ORDER BY department
# doing the above sql solved the problem I had to join the sub query mini table to the main table comparing the departments the key was realizing i had to join those two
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
I at first thought i could do this via filtering but that wasnt possible and had to go back and rethink the structure.

**Key insight:**  
The key insight was realizing i could join my mini table to the full employee on

**Pattern to remember:**  
if grabbing an avg we need to join the sub query table
