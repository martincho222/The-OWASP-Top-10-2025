# A04:2025 — Cryptographic Failures

> **Ranking:** #4 (bajó desde #2 en 2021) | **Fuente oficial:** [owasp.org](https://owasp.org/Top10/2025/A04_2025-Cryptographic_Failures/)

---

## ¿Qué es?

Los fallos criptográficos son **vulnerabilidades relacionadas con la ausencia, implementación débil o uso incorrecto de criptografía**, que resultan en la exposición de datos sensibles.

> Incluye: ausencia de cifrado, algoritmos débiles o rotos, claves criptográficas filtradas y generación insegura de números aleatorios.

---

## ⚠️ Señales de vulnerabilidad

La aplicación puede ser vulnerable si:

- Usa algoritmos o protocolos criptográficos obsoletos o débiles (MD5, SHA1, DES, RC4)
- Tiene claves por defecto, genera claves débiles o reutiliza claves sin rotación
- Las claves criptográficas están en el repositorio de código
- No fuerza HTTPS en todas las páginas, o falta el header `Strict-Transport-Security`
- No valida correctamente el certificado del servidor o la cadena de confianza
- Usa modo ECB para cifrado de bloque (no autenticado)
- Usa hashes sin sal (MD5 o SHA1) para almacenar contraseñas
- Usa números aleatorios no criptográficamente seguros
- Permite degradación (*downgrade*) del protocolo o algoritmo criptográfico
- Guarda datos sensibles en caché sin restricciones

---

## ⚠️ Ejemplos de ataque

### Escenario 1: Downgrade a HTTP en red insegura

Un atacante en una red Wi-Fi insegura degrada la conexión de HTTPS a HTTP, intercepta el tráfico, roba la cookie de sesión y secuestra la cuenta del usuario.

### Escenario 2: Hashes de contraseñas sin sal

La base de datos almacena contraseñas con hashes MD5 sin sal. Un atacante obtiene la base de datos mediante un fallo de subida de archivos y crackea todos los hashes con *rainbow tables* o GPUs en minutos.

---

## 🔎 Causas principales

- ❌ Algoritmos deprecated: MD5, SHA1, CBC mode, RSA sin OAEP
- ❌ Contraseñas almacenadas con hashing rápido (no bcrypt/Argon2)
- ❌ Datos sensibles en tránsito sin TLS o con versiones antiguas (< TLS 1.2)
- ❌ Claves hardcodeadas en el código fuente
- ❌ IVs (vectores de inicialización) reutilizados o predecibles
- ❌ Datos sensibles en caché (CDN, servidor, Redis) sin restricciones

---

## 🚨 Impacto potencial

- Robo de contraseñas, tarjetas de crédito, historiales médicos
- Secuestro de sesiones (*session hijacking*)
- Violación de regulaciones: GDPR, PCI DSS, HIPAA
- Suplantación de identidad

---

## ✅ Cómo prevenir

### 1. Cifrar datos sensibles en tránsito y en reposo

- Usar TLS >= 1.2 con cifrado con *forward secrecy* (FS)
- Forzar HTTPS con HSTS (`Strict-Transport-Security`)
- No usar protocolos no cifrados: FTP, STARTTLS, SMTP para datos confidenciales

```http
Strict-Transport-Security: max-age=63072000; includeSubDomains; preload
```

### 2. Algoritmos modernos para contraseñas

Usar funciones de hashing lentas y adaptativas con factor de trabajo:

```python
# Python — almacenamiento seguro de contraseñas con Argon2
from argon2 import PasswordHasher

ph = PasswordHasher()
hashed = ph.hash("contraseña_del_usuario")

# Verificación
ph.verify(hashed, "contraseña_del_usuario")
```

> Alternativas aceptadas: `yescrypt`, `scrypt`, `PBKDF2-HMAC-SHA-512`. Para sistemas legacy con bcrypt, ver [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html).

### 3. Gestión segura de claves

- Almacenar claves críticas en HSM (Hardware Security Module) o KMS cloud
- Nunca incluir claves en el repositorio de código
- Rotar claves periódicamente

### 4. No cachear datos sensibles

```http
Cache-Control: no-store
Pragma: no-cache
```

### 5. Clasificar y proteger datos según sensibilidad

Identificar qué datos están bajo regulación (GDPR, PCI DSS) y aplicar controles proporcionales. No retener datos innecesarios — los datos que no existen no pueden ser robados.

### 6. Prepararse para criptografía post-cuántica (PQC)

Los sistemas de alto riesgo deben migrar a algoritmos resistentes a computadoras cuánticas antes del 2030, siguiendo los estándares NIST PQC publicados en 2024.

---

## 🧠 Resumen rápido

| Aspecto | Detalle |
|---------|---------|
| **Ranking** | #4 OWASP Top 10:2025 |
| **Tipo de fallo** | Criptografía débil, ausente o incorrecta |
| **CWEs clave** | CWE-327 (Algoritmo débil), CWE-331 (Entropía insuficiente), CWE-319 (Texto claro en tránsito) |
| **Impacto** | Alto — exposición de datos regulados y sensibles |
| **Prevención clave** | TLS 1.2+, Argon2/scrypt, no MD5/SHA1, sin claves en código |
| **Tendencia** | Preparar migración a Post-Quantum Cryptography (PQC) |

---

[← A03: Software Supply Chain](A03-Software-Supply-Chain-Failures.md) | [Volver al índice](README.md) | [A05: Injection →](A05-Injection.md)
