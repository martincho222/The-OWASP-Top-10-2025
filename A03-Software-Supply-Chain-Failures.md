# A03:2025 — Software Supply Chain Failures

> **Ranking:** #3 (nueva categoría expandida desde "Vulnerable Components") | **Fuente oficial:** [owasp.org](https://owasp.org/Top10/2025/A03_2025-Software_Supply_Chain_Failures/)

---

## ¿Qué es?

Los fallos en la cadena de suministro de software son **compromisos o roturas en el proceso de construir, distribuir o actualizar software**. Generalmente causados por vulnerabilidades o cambios maliciosos en código de terceros, herramientas o dependencias de las que el sistema depende.

> Fue la categoría #1 en la encuesta comunitaria, con el 50% de participantes votándola como el riesgo más crítico.

---

## ⚠️ Señales de vulnerabilidad

Eres vulnerable si:

- No rastrear las versiones de todos los componentes usados (directos y transitivos)
- El software, OS, servidor web, DBMS, APIs o librerías están desactualizados o sin soporte
- No escaneas vulnerabilidades regularmente ni estás suscrito a boletines de seguridad
- No tienes un proceso de gestión de cambios en tu supply chain (CI/CD, IDEs, registros de artefactos, etc.)
- Usas componentes de fuentes no confiables en entornos de producción
- Tu pipeline CI/CD tiene seguridad más débil que los sistemas que construye y despliega
- No existe separación de responsabilidades: una sola persona puede escribir código y promoverlo a producción sin supervisión

---

## ⚠️ Ejemplos de ataque reales

### Escenario 1: SolarWinds (2019)

Un proveedor de confianza fue comprometido con malware, infectando actualizaciones legítimas que ~18,000 organizaciones instalaron.

### Escenario 2: Bybit (2025)

Robo de $1.5 mil millones causado por un ataque a la cadena de suministro en software de wallet que solo se ejecutaba bajo condiciones específicas del objetivo.

### Escenario 3: Shai-Hulud npm Worm (2025)

El primer gusano auto-propagante del ecosistema npm. Infectó versiones de paquetes populares, exfiltró tokens npm y propagó versiones maliciosas a más de 500 paquetes antes de ser detenido.

### Escenario 4: CVEs conocidos en componentes

- **CVE-2017-5638** (Struts 2): RCE que permitió acceso a datos sensibles en brechas masivas
- **CVE-2021-44228** (Log4Shell): Zero-day en Apache Log4j explotado para ransomware y cryptomining

---

## 🔎 Causas principales

- ❌ Sin Software Bill of Materials (SBOM) centralizado
- ❌ No rastrear dependencias transitivas
- ❌ Dependencias de fuentes no verificadas o sin firma
- ❌ CI/CD sin controles de integridad
- ❌ Sin separación de responsabilidades en el pipeline
- ❌ Parches aplicados mensual o trimestralmente (exposición innecesaria)

---

## 🚨 Impacto potencial

- Compromiso total de la infraestructura
- Distribución de malware a usuarios finales
- Robo de credenciales y tokens de desarrollo
- Ransomware y cifrado de sistemas críticos
- Daño reputacional y legal severo

---

## ✅ Cómo prevenir

### 1. Gestión del SBOM (Software Bill of Materials)

Generar y gestionar centralizadamente el inventario completo de dependencias directas y transitivas.

```bash
# Generar SBOM con CycloneDX (Node.js)
npx @cyclonedx/cyclonedx-npm --output sbom.json

# Analizar con OWASP Dependency-Track
```

### 2. Monitoreo continuo de vulnerabilidades

- Usar herramientas: [OWASP Dependency-Track](https://owasp.org/www-project-dependency-track/), [OWASP Dependency-Check](https://owasp.org/www-project-dependency-check/), [retire.js](https://retirejs.github.io/retire.js/)
- Suscribirse a CVE/NVD y [OSV (Open Source Vulnerabilities)](https://osv.dev/)

### 3. Solo fuentes oficiales y firmadas

Obtener componentes únicamente de repositorios oficiales con firma criptográfica verificada.

### 4. Hardening del pipeline CI/CD

- Habilitar MFA y control de acceso estricto en el repositorio de código
- Separación de responsabilidades: nadie sube código directo a producción sin revisión
- Firmar y verificar artefactos de build
- Usar *staged rollouts* o *canary deployments* al actualizar

### 5. Proceso de change management

Rastrear cambios en:

| Sistema | Qué rastrear |
|---------|-------------|
| CI/CD | Configuraciones y pipelines |
| Repositorio de código | Secrets, protección de branches |
| IDEs y extensiones | Actualizaciones periódicas |
| Registros de contenedores | Integridad de imágenes |
| Dependencias | Versiones fijadas explícitamente |

---

## 🧠 Resumen rápido

| Aspecto | Detalle |
|---------|---------|
| **Ranking** | #3 OWASP Top 10:2025 |
| **Tipo de fallo** | Cadena de suministro comprometida |
| **CWEs clave** | CWE-1104 (Unmaintained Components), CWE-1395 (Vulnerable 3rd Party) |
| **Incidencia** | 5.72% promedio — la más alta del Top 10 |
| **Impacto** | Crítico — compromiso a escala organizacional |
| **Prevención clave** | SBOM + fuentes firmadas + CI/CD hardening |

---

[← A02: Security Misconfiguration](A02-Security-Misconfiguration.md) | [Volver al índice](README.md) | [A04: Cryptographic Failures →](A04-Cryptographic-Failures.md)
