<div align="center">

# 🧹 anti-texto-basura

**Detecta y elimina los patrones de escritura generada por IA en español.**

[![License: MIT](https://img.shields.io/badge/Licencia-MIT-yellow.svg)](./LICENSE)
[![Idioma](https://img.shields.io/badge/Idioma-Español-blue.svg)]()
[![Versión](https://img.shields.io/badge/Versión-2.0-green.svg)]()
[![Basado en](https://img.shields.io/badge/Basado%20en-stop--slop-orange.svg)](https://github.com/hardikpandya/stop-slop)

<br/>

*Una skill para Claude — y una referencia para humanos — que convierte texto de IA genérico en escritura real.*

<br/>

[Ver la Skill →](./SKILL.md) · [Frases a Eliminar →](./referencias/frases.md) · [Ejemplos →](./referencias/ejemplos.md)

</div>

---

## ¿Qué es esto?

Los modelos de lenguaje en español usan **"fundamental"** y **"robusto"** con una frecuencia estadísticamente anormal, abren párrafos con *"Es importante destacar que..."*, terminan artículos con aforismos genéricos y construyen contrastes del tipo *"No se trata de X, sino de Y"* entre **3 y 5 veces más** que cualquier escritor humano. El texto fluye, pero no dice nada verificable. Podría aplicarse a cualquier industria, empresa o argumento sin cambiar una palabra.

A eso le llamamos **basura de IA** (*slop*). Este repositorio cataloga sus patrones en español y enseña a eliminarlos.

---

## Contenido

```
anti-texto-basura/
├── SKILL.md                   ← Instrucciones completas para Claude (10 reglas + sistema de puntuación)
└── referencias/
    ├── frases.md              ← 100+ frases organizadas en 8 categorías
    ├── estructuras.md         ← 12 patrones estructurales con explicación del "por qué"
    ├── vocabulario.md         ← Vocabulario sobreutilizado (tabla con columna "pregúntate")
    └── ejemplos.md            ← 10 ejemplos antes/después en español real
```

---

## Cómo usar

### Con Claude Code (skill)

Copia `SKILL.md` en tu proyecto o en `.claude/skills/`. Luego úsalo en tu prompt:

```
Revisa este texto con la skill anti-texto-basura y dame diagnóstico + versión editada.
```

### Regla rápida del 35/50

El sistema de evaluación puntúa de 1 a 10 en cinco dimensiones: **dirección, ritmo, confianza, autenticidad y densidad**.

| Puntaje | Diagnóstico |
|---|---|
| 45–50 | Publicable tal cual |
| 35–44 | Ajustes menores |
| 25–34 | Revisión significativa |
| < 25 | Reescritura completa |

---

## Diferencias con stop-slop (el original en inglés)

| Aspecto | [stop-slop](https://github.com/hardikpandya/stop-slop) | anti-texto-basura |
|---|---|---|
| Idioma | Inglés | Español |
| Frases catalogadas | ~65 | 100+ |
| Categorías de frases | 5 | 8 |
| Categoría de vocabulario inflado | ✗ | ✅ tabla con columna "pregúntate" |
| Trampas específicas del idioma | ✗ | ✅ el español admite más subordinación y oculta mejor el slop |
| Epanórtosis documentada con dato | Mencionada | ✅ explicada con frecuencia estadística (3-5x más en IA) |
| Regla de coocurrencia | ✗ | ✅ detecta acumulación de términos, no palabras aisladas |
| Ejemplos antes/después | 5 | 10 en contextos hispanohablantes |
| Frases de auto-declaración de IA | ✗ | ✅ "¡Excelente pregunta!", "Como modelo de IA..." |

---

## Contribuciones

¿Encontraste un patrón que falta? ¿Tienes un ejemplo antes/después que ilustra bien el problema?

1. Abre un issue describiendo el patrón
2. O abre un PR directo a la carpeta `referencias/`

---

## Autor

Creado por **Lucas Toledo**

[![Instagram](https://img.shields.io/badge/@eltiolucas.eth-E4405F?style=flat&logo=instagram&logoColor=white)](https://www.instagram.com/eltiolucas.eth)
[![LinkedIn](https://img.shields.io/badge/@eltiolucas-0077B5?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/eltiolucas)

Basado en [stop-slop](https://github.com/hardikpandya/stop-slop) de [Hardik Pandya](https://github.com/hardikpandya) — Licencia MIT.

---

## Licencia

[MIT](./LICENSE) — libre para usar, modificar y distribuir.
