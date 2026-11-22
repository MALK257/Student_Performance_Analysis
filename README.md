# Student Performance Analysis

## Overview
An analysis of academic performance across **3,199 students** in four departments (**Civil, Computer Science, Electrical, and Mechanical**), divided into five grade groups (**A–E**) and classified into three performance categories (**Pass, Average, Fail**). The goal is to identify which groups need academic support the most.

Built using **Power BI**.

---

## Dashboard Preview & Walkthrough
![Student Performance Dashboard](image/dashboard.png)

* **Interactive Dashboard Walkthrough (Video):** [Watch Student performance Analysis.mp4](https://github.com/MALK257/Student_Performance_Analysis/blob/main/Student%20performance%20Analysis.mp4)

---

## Business Problem
The overall pass rate is only **57.11%**, meaning **1,372 students (42.89%)** did not reach `Pass`, without a clear view of which student groups are most in need of intervention.

---

## Key Numbers

| Metric | Value | Share / Details |
| :--- | :--- | :--- |
| **Total Students** | 3,199 | Across 4 departments and 5 grade groups (A–E) |
| **Average Score** | 71.53 | Overall average across the dataset |
| **Pass** | 1,827 | **57.11%** |
| **Average** | 1,055 | **32.98%** |
| **Fail** | 317 | **9.91%** |

---

## Business Questions & Answers

1. **Overall performance?**  
   Average score is **71.53**, and the pass rate is **57.11%**.

2. **Failure or Average, which is the bigger issue?**  
   **Average** (**1,055 students; 32.98%**) is a bigger challenge than **Fail** (**317 students; 9.91%**).

3. **Distribution across grade groups?**  
   Grade **A** is the largest group (**991 students; 30.98%**), while Grade **E** is the smallest (**498 students; 15.57%**).

4. **Best and weakest groups?**  
   * **Average score:** Grade **E** ranks best and Grade **A** ranks lowest.
   * **Pass rate:** Highest in Grade **E (61.65%)**, followed by Grade **D (61.44%)**; lowest in Grade **C (53.38%)**, which also has the highest **Average** share (**36.36%**).
   * **Fail rate:** Highest in Grade **B (11.20%)** and lowest in Grade **E (7.03%)**.
   * **Failures volume:** Grade **A** has **105 failures** — roughly **one-third** of all failing students.

5. **Does parents' education matter?**  
   Differences are very small; it is not the deciding factor on its own.

---

## Key Insights
* The weakest group changes depending on the metric: **A** by average score and failure count, **C** by pass rate, and **B** by fail rate.
* There is roughly an **8 percentage-point gap** in pass rate between the top and bottom groups.

---

## Recommendations
1. Focus on **Average** students: moving every **100 students** to `Pass` adds about **3.1 percentage points** to the pass rate.
2. Start with **Grade A**: largest group, most failures, and lowest average score.
3. Support **Grade C**: lowest pass rate and highest share of `Average` students.
4. Monitor **Grade B** early to reduce the failure rate.
5. Compare teaching and assessment practices in **Grades D and E** (pass rates above **61%**) with other groups.
6. Do not rely on parents' education alone when planning support.
7. Repeat the analysis per department, as overall averages can hide differences between departments.
