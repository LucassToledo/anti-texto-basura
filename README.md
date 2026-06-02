# Prosa Limpia

**Una skill para detectar y eliminar patrones de escritura generada por IA en español.**

Versión en español de [stop-slop](https://github.com/hardikpandya/stop-slop) — más completa, con categorías originales y adaptada a las trampas específicas del castellano.

---

## El Problema

Los modelos de lenguaje escriben en español con patrones estadísticamente predecibles: usan "fundamental" y "robusto" con una frecuencia antinatural, abren párrafos con "Es importante destacar que...", terminan artículos con aforismos genéricos, y construyen contrastes del tipo "No se trata de X, sino de Y" entre tres y cinco veces más que cualquier escritor humano.

El resultado no es texto incorrecto. Es texto homogéneo. Texto que suena fluido pero no dice nada verificable. Texto que podría aplicarse a cualquier industria, cualquier empresa, cualquier argumento.

A eso le llamamos basura de IA (*slop*).

---

## Qué Contiene Este Repositorio

```
prosa-limpia/
├── SKILL.md                   ← La skill: instrucciones completas para editar texto
└── referencias/
    ├── frases.md              ← 100+ frases a eliminar por categoría
    ├── estructuras.md         ← 12 patrones estructurales con ejemplos
    ├── vocabulario.md         ← Vocabulario sobreutilizado (categoría nueva)
    └── ejemplos.md            ← 10 ejemplos antes/después en español
```

---

## Diferencias con stop-slop Original

| Aspecto | stop-slop (original) | prosa-limpia (esta versión) |
|---|---|---|
| Idioma | Inglés | Español |
| Frases catalogadas | ~65 | 100+ |
| Categorías | 5 | 7 (+ Vocabulario Sobreutilizado y Extremos Perezosos) |
| Ejemplos antes/después | 5 | 10 |
| Tabla de vocabulario | No | Sí — con columna "pregúntate" |
| Trampas del idioma | No aplica | Sección específica de por qué el español oculta mejor el slop |
| Epanórtosis documentada | Mencionada | Explicada con dato estadístico (3-5x más en IA) |
| Coocurrencia como señal | No | Sí — regla de acumulación |

---

## Cómo Usar

### Con Claude Code

Copia `SKILL.md` en tu proyecto o en `.claude/skills/`. Luego menciona la skill en tu prompt:

```
Revisa este texto con la skill prosa-limpia y dame el diagnóstico + versión editada.
```

### Como Referencia Manual

1. Lee tu texto y busca patrones en `referencias/frases.md`
2. Identifica estructuras problemáticas en `referencias/estructuras.md`
3. Haz Ctrl+F con palabras de `referencias/vocabulario.md`
4. Reescribe usando `referencias/ejemplos.md` como modelo
5. Evalúa con el sistema de puntuación en `SKILL.md`

### Regla del 35/50

Si el texto puntúa menos de 35 en el sistema de evaluación de `SKILL.md`, no edites — reescribe desde cero. La edición de texto muy inflado produce texto moderadamente inflado. La reescritura produce texto real.

---

## El Patrón que más Delata

La **epanórtosis enfática** — la construcción "No es X, sino Y" — aparece en textos de IA con una frecuencia 3-5 veces superior a la escritura humana. Un solo uso puede ser elegante. Tres en el mismo artículo revelan el molde.

---

## Licencia

MIT — igual que el proyecto original.

Basado en [stop-slop](https://github.com/hardikpandya/stop-slop) de Hardik Pandya.
Extensiones y adaptación al español por Lucas Toledo / [Growlab](https://growlab.com.ar).
