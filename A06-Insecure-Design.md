# A06:2025 — Insecure Design

> **Ranking:** #6 (bajó desde #4 en 2021) | **Fuente oficial:** [owasp.org](https://owasp.org/Top10/2025/A06_2025-Insecure_Design/)

---

## ¿Qué es?

El diseño inseguro es una **categoría amplia que representa distintas debilidades**, expresadas como "controles de seguridad faltantes o ineficaces en el diseño" de la aplicación.

> Hay una diferencia importante entre diseño inseguro e implementación insegura. Un diseño seguro puede tener fallos de implementación, pero **un diseño inseguro no puede corregirse con una implementación perfecta** — los controles de seguridad necesarios simplemente no fueron creados.

---

## ⚠️ Señales de diseño inseguro

- Flujos de negocio que no definen ni validan estados inesperados
- Falta de modelado de amenazas (*threat modeling*) en la fase de diseño
- Ausencia de controles de rate limiting en flujos críticos (autenticación, pagos, reservas)
- Preguntas de seguridad como mecanismo de recuperación de contraseñas (prohibido por NIST 800-63b)
- Lógica de negocio que puede ser explotada (ej: descuentos, reservas masivas, compras automatizadas)
- No contemplar casos de uso malicioso (*misuse cases*) en la definición de requisitos

---

## ⚠️ Ejemplos de ataque

### Escenario 1: Recuperación de contraseña insegura

Un sistema de recuperación de cuenta usa "preguntas y respuestas secretas". Estas no son evidencia confiable de identidad — más de una persona puede conocer la respuesta. Esta funcionalidad debe eliminarse por diseño y reemplazarse por mecanismos más seguros (OTP, enlace por email con caducidad).

### Escenario 2: Lógica de negocio explotable

Una cadena de cines permite reservas grupales con descuento para grupos de hasta 15 personas antes de requerir un depósito. Un atacante automatiza reservas de 600 asientos en varios cines simultáneamente, causando pérdidas masivas de ingresos sin transacción completada.

### Escenario 3: Compra automatizada por bots (scalping)

El sitio e-commerce de una tienda no tiene protección anti-bot. Scalpers compran tarjetas de video de alta gama en segundos de su disponibilidad para revenderlas, creando daño reputacional y frustrando a compradores legítimos.

---

## 🔎 Causas principales

- ❌ Ausencia de threat modeling en la fase de diseño
- ❌ Requisitos de seguridad no definidos desde el inicio del proyecto
- ❌ No considerar *misuse cases* junto a los *use cases*
- ❌ Ausencia de un Secure Development Lifecycle (SDL)
- ❌ Falta de separación de responsabilidades entre capas
- ❌ No presupuestar actividades de seguridad (diseño, pruebas, revisión)

---

## 🚨 Impacto potencial

- Fraude y abuso de lógica de negocio
- Manipulación de flujos financieros o de inventario
- Bypass de controles de autenticación y autorización por diseño
- Violaciones de privacidad estructurales (no parcheables sin rediseño)

---

## ✅ Cómo prevenir

### 1. Threat Modeling en cada iteración

Integrar sesiones de modelado de amenazas en los refinamientos (*sprint planning*, etc.). Preguntas clave:

- ¿Qué puede salir mal en este flujo?
- ¿Cómo podría un atacante abusar de esta funcionalidad?
- ¿Qué pasa si un parámetro tiene un valor inesperado?

### 2. Usar patrones de diseño seguros (*secure design patterns*)

Establecer y usar una biblioteca interna de componentes y patrones de diseño seguros y probados.

### 3. Integrar seguridad en las historias de usuario

```
Historia: Como usuario, quiero recuperar mi contraseña.

Criterios de aceptación normales:
- El sistema envía un enlace al email registrado
- El enlace expira en 15 minutos
- El enlace es de un solo uso

Criterios de aceptación de seguridad (misuse cases):
- Si se solicitan múltiples resets, el sistema aplica rate limiting
- No se revelan si el email existe o no en el sistema
- El token de reset es criptográficamente aleatorio (UUID v4)
```

### 4. Escribir tests de seguridad para flujos críticos

```python
# Ejemplo: test de rate limiting en login
def test_brute_force_protection():
    for i in range(10):
        response = client.post("/login", json={
            "username": "victim@example.com",
            "password": f"wrong_password_{i}"
        })
    
    # El intento #11 debe estar bloqueado
    assert response.status_code == 429  # Too Many Requests
```

### 5. Segregar capas del sistema

Separar capas (frontend, API, backend, datos) en la red y el sistema según las necesidades de exposición y protección.

### 6. Usar OWASP SAMM

Estructurar el programa de desarrollo seguro con el [Software Assurance Maturity Model (SAMM)](https://owaspsamm.org/).

---

## 🧠 Resumen rápido

| Aspecto | Detalle |
|---------|---------|
| **Ranking** | #6 OWASP Top 10:2025 |
| **Tipo de fallo** | Controles de seguridad ausentes en el diseño |
| **CWEs clave** | CWE-269 (Privilege Mgmt), CWE-434 (File Upload), CWE-522 (Credentials insuficientemente protegidas) |
| **Diferencia clave** | No es un bug de implementación — es un fallo arquitectónico |
| **Impacto** | Alto — fraude, bypass de controles por diseño |
| **Prevención clave** | Threat Modeling + Secure Design Patterns + SDL |

---

[← A05: Injection](A05-Injection.md) | [Volver al índice](README.md) | [A07: Authentication Failures →](A07-Authentication-Failures.md)
