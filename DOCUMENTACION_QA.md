Este documento detalla la estrategia de investigación backend, extracción de registros (Logs) en servidores Linux y la ejecución de auditorías de datos mediante SQL avanzado para la plataforma "Chicago Taxi".

## 🧠 Contexto Técnico y Objetivos de QA
El equipo de desarrollo y facturación reportó tres incidencias críticas operativas en la plataforma:
1. **Errores Anónimos en Producción:** Presencia de errores HTTP 400 y 500 no capturados correctamente en la interfaz, originados a finales de diciembre de 2019.
2. **Escasez de Flota:** Quejas de usuarios por falta de disponibilidad de vehículos, requiriendo un análisis de las empresas proveedoras.
3. **Discrepancia en Ingresos y Tarifas:** Desajustes entre los ingresos reportados por la aplicación y la base de datos, además de dudas sobre el cálculo dinámico de la tarifa basada en el clima.

Como QA Data Tester, mi objetivo fue acceder a los entornos remotos (Servidor Linux y Base de Datos PostgreSQL) para auditar, extraer y cruzar la información necesaria para el diagnóstico.

---

## 🐧 Evidencia Técnica 1: Análisis de Logs en Servidor Linux (Bash)

Para aislar los registros de error del día 30 de diciembre de 2019 en el servidor remoto, utilicé la consola de comandos de Linux. Estructuré un flujo de trabajo creando directorios específicos y utilizando expresiones regulares (`grep`) para enrutar los flujos de texto hacia archivos aislados para el equipo de desarrollo.

**Secuencia de Comandos (Shell Scripting):**

```bash
# 1. Creación de directorios para aislar el bug
mkdir -p ~/bug1/events

# 2. Extracción de todas las peticiones de la fecha afectada a un archivo maestro
grep "\[30/12/2019" logs/2019/12/* > ~/bug1/main.txt

# 3. Separación de registros por código de estado HTTP (Errores del Cliente y Servidor)
grep " 400 " ~/bug1/main.txt > ~/bug1/events/400.txt 
grep " 500 " ~/bug1/main.txt > ~/bug1/events/500.txt 
# (Nota: Se detectaron peticiones maliciosas y problemas internos en rutas como /users, /events y /customers).
```

---

## 🧮 Evidencia Técnica 2: Auditoría de Base de Datos (PostgreSQL)

Para diagnosticar los problemas de negocio (falta de vehículos y discrepancia en los ingresos), me conecté a la base de datos `chicago_taxi`. A continuación, presento las sentencias SQL diseñadas para la validación:

### A. Detección de Proveedores con Flota Reducida (Uso de Agrupaciones)
El plan operativo requería 10,550 vehículos. Tras confirmar que el total real era de 5,529 taxis, extraje la lista de compañías que operaban con menos de 100 automóviles utilizando funciones de agregación y filtros avanzados.

```sql
SELECT 
    company_name, 
    COUNT(*) AS cnt 
FROM cabs 
GROUP BY company_name 
HAVING COUNT(*) < 100 
ORDER BY cnt DESC; 
```

### B. Validación del Algoritmo de Tarifas Dinámicas (Lógica Condicional)
La aplicación debe aplicar un coeficiente de x2 al precio del viaje bajo condiciones de lluvia o tormenta. Verifiqué la correcta asignación de la categoría meteorológica cruzando registros de texto:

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

### C. Análisis de Discrepancia de Ingresos (Uso de INNER JOIN)
Para investigar el bug financiero donde las ganancias no coincidían con los datos de la app, crucé la volumetría de viajes con el identificador de los taxis para una franja de fechas específica.

```sql
SELECT 
    c.company_name, 
    COUNT(t.trip_id) AS trips_amount 
FROM trips t 
INNER JOIN cabs c ON t.cab_id = c.cab_id 
WHERE t.start_ts BETWEEN '2017-11-15 00:00:00' AND '2017-11-16 23:59:59' 
GROUP BY c.company_name 
ORDER BY trips_amount DESC;
```

---
Documentación técnica estructurada por **María Auxiliadora Vélez Mendoza** - **QA Engineer**.
