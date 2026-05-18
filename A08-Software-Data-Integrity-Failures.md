# A08:2025 — Software or Data Integrity Failures

> **Ranking:** #8 (se mantiene igual que 2021) | **Fuente oficial:** [owasp.org](https://owasp.org/Top10/2025/A08_2025-Software_or_Data_Integrity_Failures/)

---

## ¿Qué es?

Los fallos de integridad de software o datos ocurren cuando **el código o la infraestructura no protegen contra la inclusión o el uso de código o datos no confiables**, tratándolos como si fueran confiables y válidos.

> Se diferencia de A03 (Supply Chain) en que se enfoca en la verificación de integridad a nivel más bajo: datos serializados, actualizaciones automáticas, plugins y librerías individuales.

---

## ⚠️ Señales de vulnerabilidad

- La aplicación usa plugins, librerías o módulos de fuentes no confiables o CDNs sin verificación de integridad
- El pipeline CI/CD no verifica la firma ni la integridad de los artefactos que consume o produce
- La funcionalidad de auto-update descarga e instala actualizaciones sin verificar la integridad criptográfica
- Datos serializados (JSON, XML, Java objects) son recibidos de clientes no confiables y procesados sin verificación
- Cookies u otros datos del cliente son usados directamente en decisiones de seguridad sin validación de integridad

---

## ⚠️ Ejemplos de ataque

### Escenario 1: Inclusión de funcionalidad web desde fuente no confiable

Una empresa tiene un DNS mapping: `support.myCompany.com` → `myCompany.SupportProvider.com`.

Esto hace que todas las cookies del dominio `myCompany.com` (incluidas las de autenticación) sean enviadas también al proveedor de soporte. Cualquier persona con acceso a la infraestructura del proveedor puede robar las cookies de todos los usuarios.

### Escenario 2: Actualizaciones de firmware sin firma

Routers domésticos, set-top boxes y dispositivos IoT que no verifican la firma criptográfica de las actualizaciones de firmware son objetivo creciente de atacantes. Una vez comprometido el firmware, no existe mecanismo de remediación hasta la siguiente versión.

### Escenario 3: Paquete descargado de fuente no oficial

Un desarrollador, sin encontrar la versión actualizada de un paquete en el gestor oficial, lo descarga de un sitio web externo. Al no estar firmado, no hay forma de verificar su integridad. El paquete contiene código malicioso.

### Escenario 4: Insecure Deserialization

Una app React llama a microservicios Spring Boot. Para mantener el estado del usuario entre requests, se serializa el objeto de sesión y se pasa de ida y vuelta en cada request.

Un atacante detecta la firma de objeto Java serializado (`rO0` en base64) y usa [Java Deserialization Scanner](https://github.com/federicodotta/Java-Deserialization-Scanner) para lograr **Remote Code Execution** en el servidor.

---

## 🔎 Causas principales

- ❌ Artefactos de build sin firma o sin verificación de firma
- ❌ Auto-updates sin verificación criptográfica
- ❌ Datos serializados de clientes usados sin validación de integridad
- ❌ CDNs o repositorios de terceros sin verificación de Subresource Integrity (SRI)
- ❌ Pipeline CI/CD con acceso sin restricciones a sistemas de producción

---

## 🚨 Impacto potencial

- Remote Code Execution (RCE) en el servidor
- Distribución de malware a usuarios finales (comprometiendo la confianza)
- Robo de sesiones y datos de usuarios
- Compromiso total de la cadena de despliegue

---

## ✅ Cómo prevenir

### 1. Verificar integridad de artefactos con firmas digitales

```bash
# Verificar firma GPG de un paquete
gpg --verify package.tar.gz.sig package.tar.gz

# npm — verificar integridad con lockfile
npm ci  # usa package-lock.json para verificar hashes exactos
```

### 2. Subresource Integrity (SRI) para recursos externos

```html
<!-- Cargar librería externa con verificación de integridad -->
<script
  src="https://cdn.example.com/library.min.js"
  integrity="sha384-oqVuAfXRKap7fdgcCY5uykM6+R9GqQ8K/ux4Nw6KW7Kq3sJ/3xXbmGJ+qDnR7Jc"
  crossorigin="anonymous">
</script>
```

### 3. Nunca deserializar datos de fuentes no confiables

```java
// ❌ Vulnerable — deserialización directa de input del usuario
ObjectInputStream ois = new ObjectInputStream(request.getInputStream());
Object obj = ois.readObject();

// ✅ Alternativa — usar formatos de datos seguros como JSON con esquema
// y validar contra un schema estricto
```

### 4. Proceso de revisión para cambios de código y configuración

Implementar pull requests obligatorios con revisión humana antes de que cualquier cambio llegue al pipeline de producción.

### 5. Segregación y control de acceso en CI/CD

```yaml
# GitHub Actions — usar entornos con aprobación requerida para producción
jobs:
  deploy-prod:
    environment:
      name: production
      url: https://app.example.com
    # Requiere aprobación manual antes de desplegar
```

---

## 🧠 Resumen rápido

| Aspecto | Detalle |
|---------|---------|
| **Ranking** | #8 OWASP Top 10:2025 |
| **Tipo de fallo** | Código/datos no confiables tratados como confiables |
| **CWEs clave** | CWE-502 (Insecure Deserialization), CWE-829 (Untrusted Control Sphere), CWE-494 (Download without Integrity Check) |
| **Impacto** | Crítico — RCE, compromiso de usuarios finales |
| **Diferencia con A03** | A03 = cadena de suministro global; A08 = integridad de datos/artefactos individuales |
| **Prevención clave** | Firma digital + SRI + no deserializar datos no confiables |

---

[← A07: Authentication Failures](A07-Authentication-Failures.md) | [Volver al índice](README.md) | [A09: Security Logging & Alerting Failures →](A09-Security-Logging-Alerting-Failures.md)
