# A07:2025 — Authentication Failures

> **Ranking:** #7 (se mantiene igual que 2021) | **Fuente oficial:** [owasp.org](https://owasp.org/Top10/2025/A07_2025-Authentication_Failures/)

---

## ¿Qué es?

Los fallos de autenticación ocurren cuando **un sistema no puede distinguir correctamente a un usuario legítimo de un atacante**, o cuando los mecanismos de identidad y sesión son débiles o explotables.

> Incluye credential stuffing, contraseñas débiles, MFA ausente, gestión insegura de sesiones y tokens.

---

## ⚠️ Señales de vulnerabilidad

La aplicación puede ser vulnerable si:

- Permite ataques automatizados como *credential stuffing* o *password spray*
- Permite fuerza bruta sin bloqueo o retraso progresivo
- Permite contraseñas débiles o conocidas ("Password1", "admin/admin")
- Permite crear cuentas con credenciales ya comprometidas en brechas anteriores
- Usa mecanismos de recuperación débiles como "preguntas secretas"
- Almacena contraseñas en texto plano, cifradas (no hasheadas) o con hashing débil
- Carece de MFA o tiene MFA con fallbacks débiles
- Expone el identificador de sesión en la URL
- Reutiliza el mismo session ID después del login exitoso
- No invalida sesiones o tokens SSO al hacer logout o por inactividad

---

## ⚠️ Ejemplos de ataque

### Escenario 1: Password Spray / Hybrid Credential Stuffing

Un atacante tiene una lista de credenciales comprometidas de brechas anteriores y aplica variaciones incrementales:

```
Winter2025 → Winter2026
ILoveMyDog6 → ILoveMyDog7, ILoveMyDog5
Password1! → Password2!, Password3!
```

Sin defensa contra automatización, la aplicación actúa como "oráculo de contraseñas".

### Escenario 2: Rotación de contraseñas forzada que promueve contraseñas débiles

Políticas que fuerzan cambios mensuales o requisitos de complejidad excesivos llevan a los usuarios a reutilizar contraseñas o incrementar un número al final. NIST 800-63 recomienda **no forzar rotación** salvo sospecha de brecha.

### Escenario 3: Sesión no invalidada en logout (SSO)

Un usuario accede desde un equipo público a un sistema SSO (correo + documentos + chat). Cierra solo el módulo de correo pero no hace logout global (SLO). Un atacante posterior puede acceder a los demás módulos usando la sesión activa del proveedor de identidad.

---

## 🔎 Causas principales

- ❌ Ausencia de MFA en sistemas críticos
- ❌ Sin protección contra brute force o credential stuffing
- ❌ Contraseñas almacenadas con hashing rápido (MD5, SHA1 sin sal)
- ❌ Session IDs predecibles, expuestos en URL o no regenerados post-login
- ❌ Sin expiración de sesión por inactividad o tiempo absoluto
- ❌ Credenciales por defecto no cambiadas en producción

---

## 🚨 Impacto potencial

- Toma de control de cuentas (*account takeover*)
- Acceso no autorizado a datos sensibles de usuarios
- Escalada de privilegios mediante cuentas comprometidas
- Fraude e impersonación

---

## ✅ Cómo prevenir

### 1. Implementar MFA (Multi-Factor Authentication)

Es la defensa más efectiva contra credential stuffing y brute force. Priorizar TOTP, passkeys o llaves de seguridad hardware sobre SMS.

### 2. Verificar contraseñas contra listas de credenciales comprometidas

```python
# Ejemplo conceptual: verificar con HaveIBeenPwned API (k-anonymity)
import hashlib, requests

def is_pwned(password: str) -> bool:
    sha1 = hashlib.sha1(password.encode()).hexdigest().upper()
    prefix, suffix = sha1[:5], sha1[5:]
    resp = requests.get(f"https://api.pwnedpasswords.com/range/{prefix}")
    return suffix in resp.text
```

### 3. Política de contraseñas alineada con NIST 800-63b

- Longitud mínima: 8 caracteres (preferir 15+)
- Permitir espacios y caracteres especiales
- **No forzar rotación periódica** a menos que haya sospecha de brecha
- No usar reglas de complejidad arbitrarias (mayúscula + número + símbolo)

### 4. Rate limiting y bloqueo progresivo en login

```javascript
// Ejemplo con express-rate-limit
const rateLimit = require("express-rate-limit");

const loginLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,  // 15 minutos
  max: 10,                    // máximo 10 intentos
  message: "Demasiados intentos. Intenta en 15 minutos.",
  standardHeaders: true,
  legacyHeaders: false,
});

app.post("/login", loginLimiter, loginHandler);
```

### 5. Mensajes de error neutros (anti-enumeración)

```
// ❌ Incorrecto — revela si el usuario existe
"La contraseña para user@example.com es incorrecta"

// ✅ Correcto — no revela información
"Credenciales inválidas"
```

### 6. Gestión segura de sesiones

- Generar un nuevo session ID con alta entropía después del login
- No exponer el session ID en la URL
- Almacenar en cookie `HttpOnly; Secure; SameSite=Strict`
- Invalidar sesión al logout, tras inactividad y tras tiempo absoluto máximo

```javascript
// Configuración segura de sesión en Express
app.use(session({
  secret: process.env.SESSION_SECRET,
  resave: false,
  saveUninitialized: false,
  cookie: {
    httpOnly: true,
    secure: true,
    sameSite: "strict",
    maxAge: 30 * 60 * 1000  // 30 minutos
  }
}));
```

---

## 🧠 Resumen rápido

| Aspecto | Detalle |
|---------|---------|
| **Ranking** | #7 OWASP Top 10:2025 |
| **Tipo de fallo** | Identidad, autenticación y gestión de sesiones débil |
| **CWEs clave** | CWE-287 (Improper Authentication), CWE-384 (Session Fixation), CWE-798 (Hard-coded Credentials) |
| **Ataques comunes** | Credential stuffing, brute force, session hijacking |
| **Impacto** | Alto — account takeover, acceso no autorizado |
| **Prevención clave** | MFA + rate limiting + sesiones seguras + NIST 800-63b |

---

[← A06: Insecure Design](A06-Insecure-Design.md) | [Volver al índice](README.md) | [A08: Software or Data Integrity Failures →](A08-Software-Data-Integrity-Failures.md)
