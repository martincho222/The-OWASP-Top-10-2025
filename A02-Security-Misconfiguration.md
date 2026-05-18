# A02:2025 — Security Misconfiguration

> **Ranking:** #2 (subió desde #5 en 2021) | **Fuente oficial:** [owasp.org](https://owasp.org/Top10/2025/A02_2025-Security_Misconfiguration/)

---

## ¿Qué es?

Security Misconfiguration ocurre cuando un sistema, aplicación o servicio en la nube **está configurado de forma incorrecta desde una perspectiva de seguridad**, creando vulnerabilidades explotables.

> El 100% de las aplicaciones testeadas presentó alguna forma de mala configuración, con una tasa de incidencia promedio del 3%.

---

## ⚠️ Señales de vulnerabilidad

La aplicación puede ser vulnerable si:

- Falta hardening de seguridad en alguna parte del stack (app, servidor, nube)
- Están habilitadas funciones, puertos, servicios o cuentas innecesarias
- Las credenciales por defecto siguen activas y sin cambiar
- Los mensajes de error exponen stack traces u información interna al usuario
- Para sistemas actualizados, las nuevas características de seguridad están deshabilitadas
- La configuración de servidores, frameworks (Spring, ASP.NET, Struts) o bases de datos no usa valores seguros
- No se envían security headers o no están configurados correctamente

---

## ⚠️ Ejemplos de ataque

### Escenario 1: Aplicaciones de ejemplo en producción

El servidor de aplicaciones viene con apps de demostración que no fueron eliminadas. Esas apps tienen vulnerabilidades conocidas, incluyendo consolas de admin con contraseñas por defecto — el atacante inicia sesión y toma control.

### Escenario 2: Directory listing habilitado

Un atacante descubre que puede listar directorios en el servidor, descarga clases Java compiladas, las descompila, y encuentra una falla crítica de control de acceso.

### Escenario 3: Stack traces en producción

La configuración del servidor devuelve mensajes de error detallados (stack traces) a los usuarios, exponiendo versiones de componentes y detalles del sistema.

### Escenario 4: Permisos abiertos en cloud

Un proveedor cloud tiene por defecto permisos de compartición abiertos a Internet, permitiendo que datos sensibles en storage sean accesibles públicamente.

---

## 🔎 Causas principales

- ❌ Ausencia de un proceso de hardening repetible y automatizado
- ❌ Entornos de dev/QA/producción con configuraciones diferentes
- ❌ Features, frameworks o documentación innecesaria instalada
- ❌ Permisos excesivos en servicios cloud
- ❌ Credenciales estáticas o secretos embebidos en código o pipelines
- ❌ No se valida la efectividad de configuraciones de seguridad

---

## 🚨 Impacto potencial

- Acceso no autorizado a sistemas y datos
- Compromiso total del servidor
- Exposición de código fuente y configuración interna
- Toma de control de cuentas de administrador

---

## ✅ Cómo prevenir

### 1. Proceso de hardening repetible y automatizado

Usar el mismo proceso para desplegar dev, QA y producción. Automatizar la configuración para minimizar errores humanos.

### 2. Plataforma mínima

Eliminar o no instalar features, componentes, documentación y samples innecesarios.

### 3. Revisar y actualizar configuraciones regularmente

Como parte del proceso de patch management, revisar notas de seguridad, actualizaciones y configuraciones cloud (ej: permisos de buckets S3).

### 4. Arquitectura segmentada

Usar segmentación, contenedores o grupos de seguridad cloud para separar componentes efectivamente.

### 5. Security headers

Enviar directivas de seguridad al cliente. Ejemplo de headers recomendados:

```http
Strict-Transport-Security: max-age=31536000; includeSubDomains
Content-Security-Policy: default-src 'self'
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Referrer-Policy: strict-origin-when-cross-origin
```

### 6. Uso de identidad federada y credenciales de corta duración

En lugar de claves estáticas embebidas en código o pipelines, usar mecanismos de rol o credenciales temporales del proveedor cloud.

### 7. Verificación automatizada de configuraciones

Validar periódicamente la efectividad de configuraciones en todos los entornos. Si no es posible automatizarlo, hacerlo manualmente al menos una vez al año.

---

## 🧠 Resumen rápido

| Aspecto | Detalle |
|---------|---------|
| **Ranking** | #2 OWASP Top 10:2025 |
| **Tipo de fallo** | Configuración insegura del sistema |
| **CWEs clave** | CWE-16 (Configuration), CWE-611 (XXE) |
| **Incidencia** | 100% de apps afectadas |
| **Impacto** | Alto — acceso a sistemas, exposición de datos |
| **Prevención clave** | Hardening automatizado + plataforma mínima |

---

[← A01: Broken Access Control](A01-Broken-Access-Control.md) | [Volver al índice](README.md) | [A03: Software Supply Chain →](A03-Software-Supply-Chain-Failures.md)
