# 📜 ARA 5777 · Cronista · Preservación de Papel

[![CI](https://github.com/allyxzs/ara5777/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5777/actions/workflows/ci.yml)
[![Pages](https://github.com/allyxzs/ara5777/actions/workflows/pages.yml/badge.svg)](https://allyxzs.github.io/ara5777/)
![Crystal](https://img.shields.io/badge/Crystal-core-000000?logo=crystal)
![License](https://img.shields.io/badge/license-MIT-green)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [Live page](https://allyxzs.github.io/ara5777/)

## Acerca de
Agente local-first y trilingüe para **Preservación de Papel** en el rol de **Cronista**. Conduce el día: guion, bienvenida y plan B.

- 📜 Primeros pasos en preservación de papel
- 📜 Rutina de preservación de papel
- 📜 Errores comunes en preservación de papel
- 📜 Revisión de preservación de papel

## Captura
![ARA 5777 screenshot](docs/screenshot.png)

## Demostración
![ARA 5777 demo](docs/demo.gif)

## Cómo usar
Abre la página en vivo, elige English, Português o Español (la elección se guarda) y usa las herramientas de la página. Tus entradas se guardan automáticamente en este navegador.

## Privacidad y límites
Todo funciona localmente: los datos quedan en tu navegador (localStorage), sin cuentas y sin rastreo. Herramienta educativa: guarda los originales y respeta la privacidad y los derechos sobre archivos familiares.

## Desarrollo
Crystal is the primary language: the tested core lives in `src/ara5777.cr` with specs in `spec/ara5777_spec.cr`; `index.html` is the local-first web interface mirroring that logic.

```sh
crystal spec
node tests/run.mjs
```
