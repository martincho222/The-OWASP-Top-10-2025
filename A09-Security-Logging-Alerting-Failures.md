# A09:2025 — Security Logging & Alerting Failures

> **Ranking:** #9 (se mantiene igual que 2021) | **Fuente oficial:** [owasp.org](https://owasp.org/Top10/2025/A09_2025-Security_Logging_and_Alerting_Failures/)

---

## ¿Qué es?

Los fallos de logging y alertas de seguridad ocurren cuando **una aplicación no registra, monitorea ni alerta adecuadamente** sobre eventos de seguridad, haciendo imposible detectar ataques, responder a incidentes y realizar análisis forenses.

> Esta categoría es **difícil de testear** y tiene mínima representación en CVEs (solo 723), pero su impacto es crítico: sin logs ni alertas, los ataques pueden pasar desapercibidos durante años.

---

## ⚠️ Señales de vulnerabilidad

- Eventos auditables (logins, logins fallidos, transacciones críticas) no son registrados o se registran de forma inconsistente
- Errores y warnings generan mensajes de log inexistentes, insuficientes o confusos
- La integridad de los logs no está protegida contra manipulación
- Los logs de aplicaciones y APIs no son monitoreados en busca de actividad sospechosa
- Los logs solo se almacenan localmente sin backup
- No existen umbrales de alerta ni procesos de escalación efectivos
- Los scans de herramientas DAST (Burp, ZAP) no disparan alertas
- La aplicación no puede detectar ni alertar sobre ataques activos en tiempo real
- Los logs exponen información sensible (PII, PHI, contraseñas, tokens) a usuarios o atacantes
- Los datos de log no están codificados correctamente (vulnerables a log injection)

---

## ⚠️ Ejemplos de ataque reales

### Escenario 1: Brecha no detectada durante 7 años

Un portal de salud infantil fue comprometido. Sin logging ni monitoreo, una parte externa tuvo que informar a la organización que un atacante había accedido y modificado registros médicos sensibles de 3.5 millones de niños. La brecha había estado activa desde 2013, más de 7 años.

### Escenario 2: Aerolínea india — datos de pasajeros durante 10 años

Una aerolínea sufrió una brecha que afectó datos personales (pasaportes, tarjetas de crédito) de millones de pasajeros acumulados durante más de 10 años. El proveedor cloud notificó a la aerolínea después de un tiempo indeterminado.

### Escenario 3: Aerolínea europea — multa GDPR de 20 millones de libras

Una aerolínea europea fue multada con £20M por una brecha GDPR causada por vulnerabilidades en su aplicación de pagos. Los atacantes recolectaron más de 400,000 registros de pago de clientes.

---

## 🔎 Causas principales

- ❌ Sin logging de eventos de seguridad críticos
- ❌ Logs solo locales y sin backup
- ❌ Sin monitoreo activo ni alertas configuradas
- ❌ Demasiados falsos positivos que hacen inviable el triage
- ❌ Playbooks de respuesta a incidentes desactualizados o inexistentes
- ❌ Datos sensibles incluidos en logs (contraseñas, tokens, PII)
- ❌ Logs manipulables (sin append-only o controles de integridad)

---

## 🚨 Impacto potencial

- Incapacidad de detectar brechas activas
- Análisis forense imposible o muy limitado
- Respuesta tardía a incidentes (días, meses, años)
- Incumplimiento regulatorio (GDPR, PCI DSS, SOX)
- Multas y daño reputacional severo

---

## ✅ Cómo prevenir

### 1. Registrar eventos de seguridad con contexto suficiente

```python
import logging
import json
from datetime import datetime

# Logger estructurado para eventos de seguridad
def log_security_event(event_type: str, user_id: str, ip: str, details: dict):
    log_entry = {
        "timestamp": datetime.utcnow().isoformat(),
        "event_type": event_type,
        "user_id": user_id,
        "ip_address": ip,
        "details": details,
        # NUNCA incluir contraseñas, tokens completos o PII sensible
    }
    logging.warning(json.dumps(log_entry))

# Uso
log_security_event("LOGIN_FAILED", "user123", "192.168.1.1", 
                   {"reason": "invalid_password", "attempt": 3})
```

**Eventos que siempre deben loggearse:**
- Logins exitosos y fallidos
- Logout
- Cambios de contraseña y MFA
- Fallos de autorización (403)
- Transacciones de alto valor
- Cambios de configuración admin

### 2. Formato estructurado y centralizado

Generar logs en formato que las soluciones SIEM puedan consumir fácilmente (JSON estructurado, CEF, LEEF).

```json
{
  "timestamp": "2025-05-18T10:30:00Z",
  "level": "WARN",
  "event": "AUTH_FAILURE",
  "user": "john.doe@example.com",
  "ip": "203.0.113.42",
  "user_agent": "Mozilla/5.0...",
  "attempt_count": 5
}
```

### 3. Proteger la integridad de los logs

- Almacenar logs en sistemas append-only (no modificables)
- Enviar a un SIEM centralizado externo al sistema que genera los logs
- Configurar alertas si los logs dejan de llegar (silencio = señal de alerta)

### 4. Definir umbrales de alerta con playbooks

| Condición | Umbral | Acción |
|-----------|--------|--------|
| Login fallidos por IP | >10 en 5 min | Bloquear IP temporalmente + alerta |
| Acceso a endpoint admin | Cualquier usuario no-admin | Alerta inmediata |
| Error 403 masivo | >50 en 1 min | Posible escaneo de permisos + alerta |
| Login exitoso desde IP nueva | - | Notificación al usuario |

### 5. Honeytokens como trampa para atacantes

Insertar tokens o registros falsos pero convincentes en la base de datos o API. Cualquier acceso a ellos genera una alerta de alta confianza sin falsos positivos.

### 6. Stack recomendado de observabilidad

- **ELK Stack**: Elasticsearch + Logstash + Kibana
- **Grafana Loki** + Promtail
- **OWASP ModSecurity Core Rule Set** (WAF)
- Herramientas cloud: AWS CloudTrail, Azure Monitor, GCP Cloud Logging

---

## 🧠 Resumen rápido

| Aspecto | Detalle |
|---------|---------|
| **Ranking** | #9 OWASP Top 10:2025 |
| **Tipo de fallo** | Ausencia de logging, monitoreo y alertas efectivas |
| **CWEs clave** | CWE-117 (Log Neutralization), CWE-532 (Sensitive Info in Logs), CWE-778 (Insufficient Logging) |
| **Impacto** | Crítico en la detección — habilita todos los otros ataques |
| **Detectabilidad** | Muy difícil de testear automáticamente |
| **Prevención clave** | Logging estructurado + SIEM + alertas con playbooks |

---

[← A08: Software or Data Integrity](A08-Software-Data-Integrity-Failures.md) | [Volver al índice](README.md) | [A10: Mishandling of Exceptional Conditions →](A10-Mishandling-Exceptional-Conditions.md)
