# Analizador de dependencias

Analiza referencias y dependencias entre componentes Intelisis.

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
