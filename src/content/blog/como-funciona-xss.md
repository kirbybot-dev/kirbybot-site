---
title: "Cómo funciona XSS y por qué importa"
description: "Cross-site scripting desde cero: qué es, cómo se explota y cómo defenderse."
date: 2025-01-15
tags: ["security", "web", "xss"]
---

## ¿Qué es XSS?

Cross-Site Scripting (XSS) es una de las vulnerabilidades web más comunes. Permite a un atacante inyectar código JavaScript malicioso en páginas que otros usuarios van a ver.

La idea básica: si una web muestra input del usuario sin sanitizarlo, un atacante puede meter un `<script>` que se ejecuta en el navegador de la víctima.

## Tipos de XSS

**Reflected XSS** — el payload va en la URL y el servidor lo refleja directo en la respuesta. Necesita que la víctima haga clic en un link malicioso.

**Stored XSS** — el payload se guarda en la base de datos (un comentario, un nombre de usuario) y se ejecuta para todos los que vean esa página. El más peligroso.

**DOM-based XSS** — el ataque ocurre completamente en el cliente, manipulando el DOM sin que el servidor esté involucrado.

## Ejemplo básico

Si una web hace algo así:

```html
<p>Hola, <?php echo $_GET['name']; ?>!</p>
```

Un atacante puede visitar:

```
https://sitio.com/?name=<script>alert('XSS')</script>
```

Y ese script se ejecuta en el navegador de cualquiera que visite esa URL.

## Cómo defenderse

1. **Escapar el output** — convertir `<` en `&lt;`, `>` en `&gt;`, etc. La mayoría de frameworks modernos hacen esto automáticamente.
2. **Content Security Policy (CSP)** — header HTTP que le dice al navegador qué scripts puede ejecutar.
3. **HTTPOnly cookies** — evita que JavaScript pueda robar las cookies de sesión.
4. **Validar y sanitizar el input** — nunca confíes en lo que manda el usuario.

## Qué aprendí practicando

Lo que más me sorprendió al hacer labs de XSS en PortSwigger Web Security Academy es lo creativos que pueden ser los payloads. Hay filtros que bloquean `<script>` pero no filtran `<img src=x onerror=...>`. La defensa tiene que ser robusta porque el ataque tiene muchísimas variantes.

---

*Recursos para practicar: [PortSwigger Web Security Academy](https://portswigger.net/web-security/cross-site-scripting) tiene labs gratuitos muy buenos.*
