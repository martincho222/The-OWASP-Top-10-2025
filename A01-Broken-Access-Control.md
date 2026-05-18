# A01:2025 — Broken Access Control

> **Ranking:** #1 | **Fuente oficial:** [owasp.org](https://owasp.org/Top10/2025/A01_2025-Broken_Access_Control/)

---

## ¿Qué es?

Se refiere a fallos en la implementación de controles de acceso que **permiten a los usuarios realizar acciones que no deberían poder hacer**.

> El sistema no valida correctamente quién puede acceder a qué.

---

## ⚠️ Ejemplos comunes

### 1. Acceso a recursos de otros usuarios (IDOR)

```http
GET /api/orders/12345   ← usuario legítimo
GET /api/orders/12346   ← accede a pedidos ajenos cambiando el ID
```

**Problema:** No se verifica que el recurso pertenece al usuario autenticado.

### 2. Escalada de privilegios

```json
{
  "role": "admin"
}
```

**Problema:** Un usuario común modifica su propio rol en la petición y obtiene acceso administrativo.

### 3. Acceso a endpoints restringidos

```http
GET /admin
```

**Problema:** No hay verificación de permisos — cualquier usuario puede acceder.

### 4. Manipulación de parámetros (IDOR)

> **IDOR** = Insecure Direct Object Reference

```http
GET /profile?user_id=1001
```

**Problema:** Cambiando el `user_id` se accede al perfil de cualquier otro usuario.

### 5. Acceso mediante métodos HTTP incorrectos

```http
POST /deleteUser   ← bloqueado
GET  /deleteUser   ← funciona sin restricción
```

**Problema:** Solo se restringe un método HTTP, dejando otros desprotegidos.

---

## 🔎 Causas principales

- ❌ Validaciones solo en el frontend, no en el backend
- ❌ Roles y permisos mal implementados
- ❌ Falta de verificación de ownership en cada request
- ❌ Uso incorrecto de JWT o sesiones
- ❌ Configuraciones incorrectas de CORS o APIs

---

## 🚨 Impacto potencial

- Exposición de datos sensibles de otros usuarios
- Manipulación o eliminación de información ajena
- Toma de control de cuentas (*account takeover*)
- Acceso no autorizado a funciones administrativas
- Violación de regulaciones de privacidad (GDPR, etc.)

---

## ✅ Cómo prevenir

### 1. Validar siempre en el backend

Nunca confiar en el cliente para aplicar restricciones de acceso.

### 2. Principio de menor privilegio

Los usuarios solo deben tener el acceso mínimo necesario para cumplir su función.

### 3. Control de acceso centralizado

Implementar una capa única de autorización (middleware, interceptor, filter).

```javascript
// Node.js — middleware de autorización por rol
function checkRole(role) {
  return (req, res, next) => {
    if (req.user.role !== role) {
      return res.status(403).json({ error: "Forbidden" });
    }
    next();
  };
}

// Uso:
app.delete("/admin/users/:id", checkRole("admin"), deleteUserHandler);
```

### 4. Evitar IDOR

- Usar identificadores aleatorios no predecibles (UUID v4)
- Validar ownership en cada consulta:

```sql
-- Verificar que el recurso pertenece al usuario actual
SELECT * FROM orders
WHERE id = :order_id
  AND user_id = :current_user_id
```

### 5. Revisar cada endpoint individualmente

No asumir que un endpoint está protegido. Auditar todos los métodos HTTP disponibles.

### 6. Registro y monitoreo

Detectar y alertar sobre patrones de acceso sospechosos (múltiples intentos de IDs secuenciales, etc.).

### 7. Testing de seguridad

- Pentesting manual orientado a control de acceso
- Herramientas: [OWASP ZAP](https://www.zaproxy.org/), [Burp Suite](https://portswigger.net/burp)

---

## 🧠 Resumen rápido

| Aspecto | Detalle |
|---------|---------|
| **Ranking** | #1 OWASP Top 10:2025 |
| **Tipo de fallo** | Control de acceso insuficiente |
| **Vector de ataque** | Red (HTTP) |
| **Impacto** | Alto — exposición de datos, escalada de privilegios |
| **Prevención clave** | Validación en backend + principio de menor privilegio |
| **Herramientas de prueba** | Burp Suite, OWASP ZAP |

---

[← Volver al índice](README.md) | [A02: Security Misconfiguration →](A02-Security-Misconfiguration.md)
