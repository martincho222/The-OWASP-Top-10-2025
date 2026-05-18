# A05:2025 — Injection

> **Ranking:** #5 (bajó desde #3 en 2021) | **Fuente oficial:** [owasp.org](https://owasp.org/Top10/2025/A05_2025-Injection/)

---

## ¿Qué es?

Una vulnerabilidad de inyección ocurre cuando **datos no confiables proporcionados por el usuario son enviados a un intérprete** (navegador, base de datos, línea de comandos) y el intérprete ejecuta parte de esos datos como comandos o consultas.

> Injection es una de las categorías más testeadas: 100% de aplicaciones fueron probadas para algún tipo de inyección, con más de 62,000 CVEs registrados.

---

## ⚠️ Tipos comunes de inyección

| Tipo | Intérprete objetivo |
|------|---------------------|
| **SQL Injection** | Base de datos SQL |
| **NoSQL Injection** | MongoDB, CouchDB |
| **OS Command Injection** | Shell del sistema operativo |
| **LDAP Injection** | Directorio LDAP |
| **XSS (Cross-Site Scripting)** | Navegador web |
| **SSTI (Server-Side Template Injection)** | Motor de plantillas |
| **Expression Language Injection** | EL/OGNL (Java EE) |
| **Prompt Injection** | Modelos de lenguaje (LLMs) — ver [OWASP LLM Top 10](https://genai.owasp.org/llm-top-10/) |

---

## ⚠️ Ejemplos de ataque

### Escenario 1: SQL Injection clásica

```java
// Código vulnerable (Java)
String query = "SELECT * FROM accounts WHERE custID='" 
               + request.getParameter("id") + "'";
```

El atacante envía `' OR '1'='1` como valor del parámetro:

```
http://example.com/app/accountView?id=' OR '1'='1
```

La query devuelve **todos** los registros de la tabla.

### Escenario 2: HQL Injection (Hibernate)

```java
// Vulnerable — concatenación directa
Query HQLQuery = session.createQuery(
  "FROM accounts WHERE custID='" + request.getParameter("id") + "'"
);
```

Payload: `' OR custID IS NOT NULL OR custID='` → devuelve todas las cuentas.

### Escenario 3: OS Command Injection

```java
// Vulnerable — ejecución directa de input del usuario
String cmd = "nslookup " + request.getParameter("domain");
Runtime.getRuntime().exec(cmd);
```

Payload: `example.com; cat /etc/passwd` → ejecuta comandos arbitrarios en el servidor.

---

## 🔎 Causas principales

- ❌ Datos del usuario concatenados directamente en consultas o comandos
- ❌ Uso de queries dinámicas sin parametrización
- ❌ Ausencia de validación y sanitización del input en el servidor
- ❌ Datos sin sanitizar usados en parámetros de búsqueda ORM
- ❌ Confianza ciega en frameworks asumiendo que son seguros por defecto

---

## 🚨 Impacto potencial

- Acceso y robo de toda la base de datos
- Bypass de autenticación
- Modificación o eliminación de datos
- Ejecución de comandos arbitrarios en el servidor
- Pivoting hacia otros sistemas internos

---

## ✅ Cómo prevenir

### 1. Usar APIs seguras con interfaces parametrizadas

La mejor defensa es separar completamente los datos de los comandos:

```java
// Java — PreparedStatement (SQL seguro)
String query = "SELECT * FROM accounts WHERE custID = ?";
PreparedStatement stmt = conn.prepareStatement(query);
stmt.setString(1, request.getParameter("id"));
ResultSet rs = stmt.executeQuery();
```

```python
# Python — query parametrizada
cursor.execute(
    "SELECT * FROM accounts WHERE custID = %s",
    (request.args.get("id"),)
)
```

```javascript
// Node.js — query parametrizada con mysql2
const [rows] = await connection.execute(
  "SELECT * FROM accounts WHERE custID = ?",
  [req.query.id]
);
```

### 2. Validación positiva de input en el servidor

Validar que el input cumpla exactamente el formato esperado (whitelist), no solo rechazar caracteres conocidos malos.

```javascript
// Validar que el ID sea solo numérico
const id = parseInt(req.query.id, 10);
if (isNaN(id)) return res.status(400).send("Invalid ID");
```

### 3. Escapar caracteres especiales (cuando no es posible parametrizar)

Para consultas dinámicas residuales, usar el mecanismo de escape específico del intérprete. Aplica especialmente para nombres de tablas o columnas que no pueden parametrizarse.

### 4. Integrar SAST/DAST en el pipeline CI/CD

- **SAST** (análisis estático): detectar patrones de concatenación peligrosa en código fuente
- **DAST** (análisis dinámico): fuzzing de todos los parámetros, headers, cookies, JSON, XML

---

## 🧠 Resumen rápido

| Aspecto | Detalle |
|---------|---------|
| **Ranking** | #5 OWASP Top 10:2025 |
| **Tipo de fallo** | Datos no confiables ejecutados como comandos |
| **CWEs clave** | CWE-79 (XSS), CWE-89 (SQL Injection), CWE-78 (OS Command Injection) |
| **CVEs totales** | >62,000 — la categoría con más CVEs del Top 10 |
| **Impacto** | Crítico — acceso total a datos, RCE |
| **Prevención clave** | Queries parametrizadas + validación de input en backend |

---

[← A04: Cryptographic Failures](A04-Cryptographic-Failures.md) | [Volver al índice](README.md) | [A06: Insecure Design →](A06-Insecure-Design.md)
