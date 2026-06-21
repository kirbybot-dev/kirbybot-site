---
title: "Recursos para aprender seguridad web gratis"
description: "La lista que hubiera querido tener cuando empecé. Ordenada por dónde empezar."
date: 2024-12-20
tags: ["recursos", "security", "web", "aprendizaje"]
---

Cuando empecé a interesarme en seguridad web no sabía por dónde empezar. Hay muchísimo contenido pero poca orientación de qué viene primero. Esta es la lista que fui armando.

## Para empezar desde cero

**[PortSwigger Web Security Academy](https://portswigger.net/web-security)** — Gratis, excelente, con teoría + labs interactivos. Cubre XSS, SQLi, CSRF, SSRF, IDOR y más. Es el recurso que más recomiendo.

**[TryHackMe](https://tryhackme.com)** — Tiene una ruta de principiante muy buena. El tier gratuito alcanza para bastante. Los rooms de Web Fundamentals son un buen punto de entrada.

**[OWASP Top 10](https://owasp.org/www-project-top-ten/)** — Lee esto. Es el mapa de las vulnerabilidades más críticas en aplicaciones web. No es un tutorial sino una referencia, pero te da el vocabulario.

## Para practicar

**[HackTheBox](https://hackthebox.com)** — Más avanzado que TryHackMe. Tienen máquinas retiradas con writeups disponibles — perfecto para aprender con guía.

**[DVWA (Damn Vulnerable Web App)](https://github.com/digininja/DVWA)** — Una app web intencionalmente vulnerable que puedes correr local. Ideal para practicar sin miedo a romper nada real.

**[CTFtime.org](https://ctftime.org)** — Calendario de CTFs y archivo de writeups. Busca CTFs etiquetados como "beginner friendly".

## Para entender el contexto

**[MDN Web Docs](https://developer.mozilla.org)** — Para entender cómo funciona la web antes de romperla. Si no entiendes cómo funciona `Same-Origin Policy` o `cookies`, es difícil entender por qué ciertas cosas son vulnerables.

**[LiveOverflow en YouTube](https://www.youtube.com/@LiveOverflow)** — Uno de los mejores canales de seguridad. Explica conceptos complejos de forma muy accesible.

## Mi orden recomendado

1. MDN — entiende HTTP, cookies, cómo funciona un navegador
2. OWASP Top 10 — lee, no tienes que entender todo de golpe
3. PortSwigger Academy — empieza por SQL Injection y XSS
4. TryHackMe — Web Fundamentals path
5. Participa en algún CTF beginner — aunque pierdas, aprendes

---

*Esta lista la actualizo cuando encuentro algo nuevo que valga la pena. Última actualización: diciembre 2024.*
