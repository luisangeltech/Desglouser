# Analizador de dependencias

Analiza referencias y dependencias entre componentes Intelisis.

## Tecnologías relevantes

- **Node.js `>=18`** (CommonJS, `node:fs`, `node:path`) y runner nativo **`node --test`**
- **JavaScript**
- **Ramda `^0.26.1`** (composición y utilidades funcionales)
- **iconv-lite `^0.5.2`** y **chardet `^0.8.0`** (detección y decodificación de codificaciones de archivo)
- **Expresiones regulares** para extracción de referencias Intelisis y SQL

## Requisitos

- Node.js 18 o posterior.
- npm.

## Instalación y uso

```bash
git clone https://github.com/luisangeltech/Desglouser.git
cd Desglouser
npm install
npm start
```

También puedes ejecutar el comando con su nombre descriptivo:

`npm run analizar:dependencias`

Los archivos de entrada se encuentran en `src/AnalizadorDependencias/Testing/`. Los resultados se escriben en `src/AnalizadorDependencias/output/`; las entradas no se sobrescriben.

## Pruebas

```bash
npm test
```

Las pruebas usan archivos temporales y verifican que los ejemplos de entrada permanezcan intactos.

## Historia

Este repositorio conserva la historia original de **Desglouser** y ahora incluye una versión ejecutable autónoma. Esta herramienta también forma parte de la [colección HerramientasIntelisis](https://github.com/luisangeltech/HerramientasIntelisis/tree/master/AnalizadorDependencias).
