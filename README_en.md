<div align="right">
  🌍 <a href="README.md">Español</a> | <strong>English</strong>
</div>

# 🐧 Data Analysis and Backend: SQL & Linux Console (Chicago Taxi)

![Project](https://img.shields.io/badge/Project-Database_&_Logs-blue) ![Language](https://img.shields.io/badge/Language-SQL_/_Bash-yellow) ![Database](https://img.shields.io/badge/Database-PostgreSQL-blue) ![Tool](https://img.shields.io/badge/Tool-Linux_Terminal-black)

#### 📌 Project Summary (STAR Methodology)
*   **Situation:** The ride-hailing app "Chicago Taxi" presented critical inconsistencies: management reported vehicle shortages, trip revenues did not match the database, and the server was logging anonymous HTTP errors in production.
*   **Task:** Act as a QA Data Tester by directly accessing the remote Linux server to track error logs and audit the PostgreSQL database to validate the mathematical integrity of trips, vehicles, and the dynamic pricing algorithm (weather-based).
*   **Action:** 
    *   **Log Analysis (Linux/Bash):** Used commands like `grep` and regular expressions to isolate requests by specific IP addresses and extracted `400 Bad Request` and `500 Internal Server Error` HTTP logs into text files for the development team.
    *   **Advanced SQL Queries:** Executed complex statements using `INNER JOIN` to cross-reference vehicle and trip tables . Applied aggregation functions (`COUNT`, `GROUP BY`, `HAVING`) to identify companies with small fleets (< 100 taxis).
    *   **Business Logic Validation:** Verified the dynamic fare calculation algorithm by evaluating weather records using `CASE WHEN` conditionals, categorizing the weather ("Good" vs "Bad") to apply the correct pricing multiplier.
*   **Result:** Successfully isolated hundreds of critical error logs on the server . At the database level, the exact volume of trips per company was extracted, allowing the billing team to fix the revenue discrepancy bug.

---

#### 🛠️ Tech Stack and Tools [2]
*   **Relational Databases:** PostgreSQL.
*   **Query Languages:** SQL (`JOIN`s, Subqueries, Aggregations, `CASE`).
*   **Server Environment:** Linux OS, Terminal/Console.
*   **Shell Commands (Bash):** `grep`, `mkdir`, stream redirection (`>`), Regex .
*   **Testing Areas:** Data Integrity Testing, Log Analysis, Backend Testing.

---

#### 💻 Code Sample: SQL Validation (Dynamic Fares) 
To ensure the system applied a fare surcharge ("multiplier 2") when weather conditions were adverse, I extracted and categorized data using conditional SQL queries:

```sql
SELECT 
    ts,
    CASE
        WHEN description ILIKE '%rain%' OR description ILIKE '%storm%' THEN 'Bad'
        ELSE 'Good'
    END AS weather_conditions
FROM weather_records
WHERE ts BETWEEN '2017-11-05 00:00:00' AND '2017-11-06 00:00:00'
ORDER BY ts;
```
---
🧑‍💻 Technical Profile: María Auxiliadora Vélez Mendoza - QA Engineer