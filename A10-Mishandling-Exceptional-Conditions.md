# A10:2025 — Mishandling of Exceptional Conditions

> **Ranking:** #10 (nueva categoría en 2025) | **Fuente oficial:** [owasp.org](https://owasp.org/Top10/2025/A10_2025-Mishandling_of_Exceptional_Conditions/)

---

## ¿Qué es?

El manejo incorrecto de condiciones excepcionales ocurre cuando los programas **fallan en prevenir, detectar y responder a situaciones inusuales e impredecibles**, llevando a crashes, comportamiento inesperado y, en muchos casos, vulnerabilidades de seguridad.

> Categoría nueva en 2025 que consolida CWEs de manejo de errores que antes estaban dispersos bajo "poor code quality". Tiene 24 CWEs mapeados y más de 769,000 ocurrencias registradas.

---

## ⚠️ Las 3 formas de fallo

Una condición excepcional es manejada incorrectamente cuando la aplicación:

1. **No previene** que ocurra la situación inusual
2. **No detecta** la situación mientras ocurre
3. **No responde** adecuadamente (o no responde) después

> Cuando una aplicación no sabe cuál es su próxima instrucción, una condición excepcional ha sido manejada incorrectamente.

---

## ⚠️ Tipos de vulnerabilidades resultantes

- Errores de lógica (*logic bugs*)
- Desbordamientos (*overflows*)
- Condiciones de carrera (*race conditions*)
- Transacciones fraudulentas (por estado inconsistente)
- Problemas de memoria, estado, recursos y temporización
- Bypass de autenticación y autorización por manejo de error incorrecto

---

## ⚠️ Ejemplos de ataque

### Escenario 1: Denial of Service por agotamiento de recursos

Una aplicación captura excepciones en la subida de archivos pero no libera los recursos correctamente. Cada excepción deja recursos bloqueados. El atacante genera excepciones repetidas hasta agotar todos los recursos del servidor.

### Escenario 2: Exposición de datos sensibles por errores de base de datos

```
// ❌ Error expuesto al usuario
SqlException: You have an error in your SQL syntax; 
check the manual that corresponds to your MySQL server 
version 8.0.32 for the right syntax to use near 
'FROM users WHERE email='test@' at line 1
```

El atacante usa estos mensajes de error como reconocimiento (*reconnaissance*) para construir un ataque SQL Injection más preciso.

### Escenario 3: Corrupción de estado en transacciones financieras

Un atacante interrumpe una transacción multi-paso mediante disrupciones de red. El orden de operaciones es:
1. Débitar cuenta origen
2. Acreditar cuenta destino  
3. Registrar transacción

Si el sistema no hace rollback completo ante un error en el paso 2 o 3, el atacante puede vaciar la cuenta origen sin que los fondos lleguen al destino, o explotar una race condition para enviar dinero múltiples veces.

---

## 🔎 Causas principales

- ❌ Captura de excepciones genéricas sin manejo específico
- ❌ Errores de bajo nivel propagados sin tratamiento hasta el usuario
- ❌ Transacciones no revertidas completamente ante error (*failing open*)
- ❌ Ausencia de validación de input que genera condiciones excepcionales
- ❌ Sin límites de recursos: rate limiting, quotas, timeouts
- ❌ Manejo de excepciones inconsistente entre módulos del sistema
- ❌ Mensajes de error con información sensible del sistema

---

## 🚨 Impacto potencial

- Denegación de servicio (DoS)
- Exposición de información del sistema para reconocimiento
- Bypass de controles de seguridad ("failing open")
- Corrupción de datos y transacciones financieras
- RCE y escalada de privilegios por condiciones de carrera

---

## ✅ Cómo prevenir

### 1. Manejo de excepciones específico y cercano al origen

```java
// ❌ Incorrecto — captura genérica, sin acción significativa
try {
    processPayment(order);
} catch (Exception e) {
    // ignorado silenciosamente
}

// ✅ Correcto — manejo específico, logging, rollback y respuesta al usuario
try {
    processPayment(order);
} catch (InsufficientFundsException e) {
    log.warn("Payment failed - insufficient funds: userId={}", userId);
    throw new PaymentException("Fondos insuficientes", e);
} catch (DatabaseException e) {
    log.error("Payment DB error: userId={}", userId, e);
    transactionManager.rollback();
    throw new PaymentException("Error interno. Intente de nuevo.", e);
}
```

### 2. Fallar cerrado (*fail closed*), nunca abierto (*fail open*)

```python
# ❌ Failing open — ante error, permite el acceso
def check_permission(user, resource):
    try:
        return permission_service.check(user, resource)
    except Exception:
        return True  # ← PELIGROSO: ante error, concede acceso

# ✅ Failing closed — ante error, deniega el acceso
def check_permission(user, resource):
    try:
        return permission_service.check(user, resource)
    except Exception as e:
        log.error("Permission check failed for user=%s", user.id, exc_info=e)
        return False  # ← SEGURO: ante error, deniega acceso
```

### 3. Mensajes de error seguros para el usuario

```javascript
// ❌ Expone detalles internos
res.status(500).json({ 
  error: "ECONNREFUSED: connect ECONNREFUSED 127.0.0.1:5432"
});

// ✅ Mensaje genérico + logging detallado interno
logger.error("Database connection failed", { error: err, userId });
res.status(500).json({ 
  error: "Error interno del servidor. Referencia: REF-20250518-001"
});
```

### 4. Rollback completo de transacciones parciales

Cualquier transacción multi-paso debe ser completamente revertida si cualquier paso falla:

```python
with db.transaction():
    try:
        account.debit(amount)
        destination.credit(amount)
        audit_log.record(transaction)
    except Exception:
        db.rollback()  # Revierte TODOS los pasos
        raise
```

### 5. Rate limiting y límites de recursos

```python
# Limitar tamaño de archivos subidos
MAX_UPLOAD_SIZE = 10 * 1024 * 1024  # 10 MB
if len(request.data) > MAX_UPLOAD_SIZE:
    raise FileTooLargeError("Archivo demasiado grande")

# Limitar tiempo de procesamiento
with timeout(seconds=30):
    process_request()
```

### 6. Handler global de excepciones como última línea de defensa

```java
// Spring Boot — handler global
@RestControllerAdvice
public class GlobalExceptionHandler {
    
    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponse> handleUnexpected(Exception ex) {
        String ref = UUID.randomUUID().toString();
        log.error("Unhandled exception [ref={}]", ref, ex);
        return ResponseEntity.status(500)
            .body(new ErrorResponse("Error inesperado. Ref: " + ref));
    }
}
```

---

## 🧠 Resumen rápido

| Aspecto | Detalle |
|---------|---------|
| **Ranking** | #10 OWASP Top 10:2025 |
| **Tipo de fallo** | Manejo incorrecto de errores y condiciones excepcionales |
| **CWEs clave** | CWE-209 (Error con info sensible), CWE-476 (NULL Pointer), CWE-636 (Failing Open) |
| **Ocurrencias** | 769,581 — la más alta del Top 10 2025 |
| **Impacto** | Alto — DoS, exposición de datos, bypass de controles |
| **Prevención clave** | Fail closed + rollback completo + mensajes de error seguros |

---

[← A09: Security Logging & Alerting](A09-Security-Logging-Alerting-Failures.md) | [Volver al índice](README.md)
