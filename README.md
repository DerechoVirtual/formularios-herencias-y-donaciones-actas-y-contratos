# Herencias, testamentos y donaciones — Actas, estatutos y escrituras y Contratos y pactos

> Plugin `formularios-herencias-y-donaciones-actas-y-contratos` · **66 formularios** · normativa revisada el 25-11-2026 · requiere Jurisprudenciator

## Para qué sirve

Para las sucesiones: testamentos (también forales), aceptación y renuncia de la herencia, declaración de herederos, partición y división judicial, legítimas, colación, desheredación, albaceas y contadores-partidores, y donaciones.

Esta parte reúne: **Actas, estatutos y escrituras y Contratos y pactos**.

Cada formulario es una skill: Claude lo rellena contigo paso a paso y te entrega el documento en Word, con las normas comprobadas en el BOE a través de Jurisprudenciator.

## Jurisprudenciator es imprescindible

El plugin trae el conector Jurisprudenciator y cada skill trabaja siempre con él. Antes de redactar, Claude comprueba que responde; si no está conectado, se para y no redacta nada. Todos los datos jurídicos del documento (artículos vigentes, sentencias con su ECLI, datos registrales) salen de Jurisprudenciator, nunca de memoria. Para conectarlo: https://jurisprudenciator.lexiaipro.org/instalacion (en Claude Code, con `/mcp`).

## Cómo se usa

1. Pide el documento con tus palabras; Claude elige el formulario.
2. Si no lo encuentra, usa el índice: `/formularios-herencias-y-donaciones-actas-y-contratos:indice`.
3. Dale los datos del caso y resuelve las opciones que te plantee. Recibirás el borrador en Word y, en el chat, lo pendiente, las normas comprobadas y el plazo.

El resultado es un borrador para que lo revise un profesional antes de usarlo.

## Instalación

En Claude Code:

```
/plugin marketplace add DerechoVirtual/formularios-herencias-y-donaciones-actas-y-contratos
/plugin install formularios-herencias-y-donaciones-actas-y-contratos@formularios-herencias-y-donaciones-actas-y-contratos
```

En Claude (web, escritorio o Cowork): **Personalizar → Plugins → Añadir marketplace** con `https://github.com/DerechoVirtual/formularios-herencias-y-donaciones-actas-y-contratos`.

## Otras partes de esta colección

Los formularios de «Herencias, testamentos y donaciones» están repartidos en varios plugins. Instala los que necesites:

- [formularios-herencias-y-donaciones](https://github.com/DerechoVirtual/formularios-herencias-y-donaciones): Demandas y solicitudes I
- [formularios-herencias-y-donaciones-demandas-2](https://github.com/DerechoVirtual/formularios-herencias-y-donaciones-demandas-2): Demandas y solicitudes II
- [formularios-herencias-y-donaciones-escritos-y-documentos](https://github.com/DerechoVirtual/formularios-herencias-y-donaciones-escritos-y-documentos): Contestaciones y oposiciones, Recursos, Escritos de trámite y Comunicaciones y cartas

## Formularios

Este plugin trae 66 formularios. La lista completa, con el código y el nombre de cada skill, está en el índice (`skills/indice/SKILL.md`), que también puedes invocar con `/formularios-herencias-y-donaciones-actas-y-contratos:indice`.

## Privacidad y licencia

Ver `PRIVACY.md` y `LICENSE`.
