<div align="right">
  🌍 <strong>Español</strong> | <a href="README_en.md">English</a>
</div>

# 🐧 Análisis de Datos y Backend: SQL & Linux Console (Chicago Taxi)

![Project](https://img.shields.io/badge/Project-Database_&_Logs-blue) ![Language](https://img.shields.io/badge/Language-SQL_/_Bash-yellow) ![Database](https://img.shields.io/badge/Database-PostgreSQL-blue) ![Tool](https://img.shields.io/badge/Tool-Linux_Terminal-black)

## 📌 Resumen del Proyecto (Metodología STAR)

*   **Situación:** La aplicación de transporte "Chicago Taxi" presentaba inconsistencias críticas: la gerencia reportaba escasez de vehículos, los ingresos por viajes no coincidían con la base de datos y el servidor registraba errores HTTP anónimos en producción. 
*   **Tarea:** Actuar como QA Data Tester accediendo directamente al servidor remoto Linux para rastrear los registros de errores (Logs) y auditar la base de datos PostgreSQL para validar la integridad matemática de los viajes, vehículos y el algoritmo de tarifas dinámicas (basado en el clima).
*   **Acción:** 
    *   **Análisis de Logs (Linux/Bash):** Utilicé comandos como `grep` y expresiones regulares para aislar peticiones por direcciones IP específicas y extraje registros de errores HTTP `400 Bad Request` y `500 Internal Server Error` hacia archivos de texto para el equipo de desarrollo.
    *   **Consultas SQL Avanzadas:** Ejecuté sentencias complejas utilizando `INNER JOIN` para cruzar tablas de vehículos y viajes. Apliqué funciones de agregación (`COUNT`, `GROUP BY`, `HAVING`) para identificar empresas con flotas reducidas (< 100 taxis).
    *   **Validación de Lógica de Negocio:** Verifiqué el algoritmo de cálculo de tarifas dinámicas evaluando registros meteorológicos mediante condicionales `CASE WHEN`, categorizando el clima ("Good" vs "Bad") para aplicar el coeficiente correcto al precio.
*   **Resultado:** Se aislaron exitosamente cientos de logs de error críticos en el servidor. A nivel de base de datos, se extrajo la volumetría exacta de viajes por compañía, permitiendo al equipo de facturación corregir el bug de discrepancia en las ganancias reportadas.

---

## 🛠️ Stack Tecnológico y Herramientas

*   **Bases de Datos Relacionales:** PostgreSQL.
*   **Lenguajes de Consulta:** SQL (JOINs, Subqueries, Agregaciones, CASE).
*   **Entorno de Servidor:** Linux OS, Terminal/Consola.
*   **Comandos Shell (Bash):** `grep`, `mkdir`, redirección de flujos (`>`), Regex.
*   **Áreas de Testing:** Data Integrity Testing, Log Analysis, Backend Testing.

---

## 💻 Muestra de Código: Validación SQL (Tarifas Dinámicas)

Para asegurar que el sistema aplicara un recargo en la tarifa ("coeficiente 2") cuando las condiciones climáticas eran adversas, extraje y categoricé los datos usando consultas condicionales en SQL:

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

🧑‍💻 Perfil Técnico: **María Auxiliadora Vélez Mendoza** - QA Engineer