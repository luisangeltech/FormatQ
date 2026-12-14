# Formateador Intelisis

Normaliza componentes Intelisis y guarda el resultado por separado.

## Requisitos

- Node.js 18 o posterior.
- npm.

## Instalación y uso

```bash
git clone https://github.com/luisangeltech/FormatQ.git
cd FormatQ
npm install
npm start
```

También puedes ejecutar el comando con su nombre descriptivo:

`npm run formatear:intelisis`

Los archivos de entrada se encuentran en `src/FormateadorIntelisis/Testing/`. Los resultados se escriben en `src/FormateadorIntelisis/output/`; las entradas no se sobrescriben.

## Pruebas

```bash
npm test
```

Las pruebas usan archivos temporales y verifican que los ejemplos de entrada permanezcan intactos.

## Historia

Este repositorio conserva la historia original de **FormatQ** y ahora incluye una versión ejecutable autónoma. Esta herramienta también forma parte de la [colección HerramientasIntelisis](https://github.com/luisangeltech/HerramientasIntelisis/tree/master/FormateadorIntelisis).
