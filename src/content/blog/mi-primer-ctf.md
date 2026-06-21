---
title: "Mi primer CTF: lo que aprendí perdiendo"
description: "Crónica honesta de participar en un CTF siendo principiante. Spoiler: resolví muy poco, aprendí mucho."
date: 2025-01-08
tags: ["ctf", "security", "aprendizaje"]
---

## El contexto

Llevaba unas semanas en TryHackMe cuando vi que había un CTF abierto para principiantes. Pensé "¿qué puede salir mal?" Spoiler: no resolví casi nada, pero fue la mejor lección que he tenido.

## Qué es un CTF

Capture The Flag — competencias de ciberseguridad donde hay retos de distintas categorías (web, criptografía, OSINT, forense, reversing) y tienes que encontrar una "flag", normalmente un texto con formato `FLAG{algo_aqui}`.

## Mi experiencia

Entré con demasiada confianza. Los primeros retos de web parecían sencillos pero me trabé en el segundo. Estuve 3 horas intentando un reto de SQL injection que "no era tan difícil según los puntos".

Lo que pasó: sí sabía qué era SQL injection en teoría. Pero la práctica es completamente diferente. El reto tenía un WAF (firewall de aplicación web) que bloqueaba los payloads básicos. Tuve que buscar técnicas de bypass que ni sabía que existían.

## Lo que sí resolví

- Un reto de criptografía básica (cifrado César — bastante simple)
- Un reto de OSINT donde había que encontrar información de una persona ficticia usando Google

Dos retos de 15. No exactamente glorioso.

## Lo que aprendí

**Que la teoría no es suficiente.** Puedes leer sobre XSS, SQLi, buffer overflows. Pero resolver un reto real requiere creatividad y conocer las variantes.

**Que perder tiene valor.** Después del CTF leí writeups de los retos que no pude resolver. Aprendí más esas 2 horas leyendo soluciones que semanas de teoría.

**Que la comunidad es buena onda.** Muchos CTFs tienen Discord donde la gente ayuda sin dar las respuestas directas.

## Qué hice diferente después

Empecé a hacer labs de PortSwigger y TryHackMe más sistemáticamente, no solo leer. Ahora cuando leo algo lo practico inmediatamente.

---

*Si quieres empezar en CTFs: [picoCTF](https://picoctf.org) y [CTFtime.org](https://ctftime.org) son buenos puntos de partida.*
