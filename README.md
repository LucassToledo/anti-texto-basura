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

Los modelos de lenguaje escriben en español con patrones estadísticamente predecibles.

Usan **"fundamental"** y **"robusto"** con una frecuencia antinatural. Abren párrafos con *"Es importante destacar que..."*. Terminan artículos con aforismos genéricos. Construyen contrastes del tipo *"No se trata de X, sino de Y"* entre **3 y 5 veces más** que cualquier escritor humano.

El resultado no es texto incorrecto. Es texto **homogéneo**. Texto que suena fluido pero no dice nada verificable. Texto que podría aplicarse a cualquier industria, empresa o argumento.

A eso le llamamos **basura de IA** (*slop*).

Este repositorio es un sistema para identificarla y eliminarla — en español, con los patrones específicos del castellano.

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

### Como referencia manual

1. Abre tu texto y busca patrones en [`referencias/frases.md`](./referencias/frases.md)
2. Revisa estructuras problemáticas en [`referencias/estructuras.md`](./referencias/estructuras.md)
3. Haz Ctrl+F con palabras de [`referencias/vocabulario.md`](./referencias/vocabulario.md)
4. Reescribe siguiendo los modelos de [`referencias/ejemplos.md`](./referencias/ejemplos.md)
5. Evalúa con el sistema de puntuación de [`SKILL.md`](./SKILL.md)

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
| Categoría de vocabulario inflado | ✗ | ✅ con tabla "pregúntate" |
| Trampas específicas del idioma | ✗ | ✅ el español oculta mejor el slop |
| Epanórtosis documentada con dato | Mencionada | ✅ explicada (3-5x más en IA) |
| Regla de coocurrencia | ✗ | ✅ no es una palabra, es la acumulación |
| Ejemplos antes/después | 5 | 10 en contextos hispanohablantes |
| Frases de auto-declaración de IA | ✗ | ✅ "¡Excelente pregunta!", "Como modelo de IA..." |

---

## El patrón que más delata

La **epanórtosis enfática** — la construcción *"No es X, sino Y"* — aparece en textos de IA con una frecuencia 3 a 5 veces superior a la escritura humana (datos: Filippo Lubrano, 2024).

Un solo uso puede ser elegante. Tres en el mismo artículo revelan el molde.

---

## Contribuciones

¿Encontraste un patrón que falta? ¿Tienes un ejemplo antes/después que ilustra bien el problema?

1. Abre un issue describiendo el patrón
2. O hace un PR directo a la carpeta `referencias/`

Cada archivo tiene una estructura clara — es fácil añadir sin romper la coherencia.

---

## Autor

Creado por **Lucas Toledo**

[![Instagram](https://img.shields.io/badge/@eltiolucas.eth-E4405F?style=flat&logo=instagram&logoColor=white)](https://www.instagram.com/eltiolucas.eth)
[![LinkedIn](https://img.shields.io/badge/@eltiolucas-0077B5?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/eltiolucas)

Basado en [stop-slop](https://github.com/hardikpandya/stop-slop) de [Hardik Pandya](https://github.com/hardikpandya) — Licencia MIT.

---

## Licencia

[MIT](./LICENSE) — libre para usar, modificar y distribuir.
