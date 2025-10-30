# Atlas InnerSource BCP Portal

**Autors:** Framework Backend 

# InnerSource BCP

Bienvenido al proyecto InnerSource BCP Portal. Esta guía te ayudará a desplegar la aplicación y ejecutar las pruebas unitarias.

## Tabla de Contenidos

- [Requisitos Previos](#requisitos-previos)
- [Despliegue](#despliegue)
- [Ejecutar Pruebas](#ejecutar-pruebas)
- [Contribuciones](#contribuciones)
- [Licencia](#licencia)

## Requisitos Previos

Asegúrate de tener instalado lo siguiente en tu máquina:

- [Node.js](https://nodejs.org/) (versión 14 o superior)
- [npm](https://www.npmjs.com/) (incluido con Node.js)
- [Git](https://git-scm.com/) (opcional, para clonar el repositorio)

## Despliegue

1. **Instala las dependencias:**

   ```bash
   npm install
   ```

2. **Inicia un servidor local:**

   Puedes usar un servidor estático como `http-server` o `live-server`. Si no tienes `http-server` instalado, puedes instalarlo globalmente:

   Para Windows:
   ```bash
   npm install -g http-server
   ```

   Para Mac:
   ```bash
   npm install -g http-server
   ```

   Luego, ejecuta el servidor:

   ```bash
   http-server . -p 8000
   ```

   Abre tu navegador y ve a `http://localhost:8000` para ver la aplicación en acción.

## Ejecutar Pruebas

1. **Asegúrate de que las dependencias estén instaladas:**

   Si no lo has hecho, ejecuta:

   ```bash
   npm install
   ```

2. **Ejecutar Pruebas

2.1. **Instala las dependencias de pruebas:**

   Para Windows y Mac:
   ```bash
   # Instalar Jest y dependencias necesarias
   npm install --save-dev jest jest-environment-jsdom @testing-library/jest-dom
   
   # Instalar otras dependencias de desarrollo
   npm install --save-dev identity-obj-proxy
   ```

2.2. **Configura Jest:**

   Asegúrate de que tu package.json incluya la configuración de Jest:
   ```json
   {
     "scripts": {
       "test": "jest --verbose",
       "test:watch": "jest --watch"
     },
     "jest": {
       "testEnvironment": "jsdom"
     }
   }
   ```

2.3. **Ejecuta las pruebas:**

   Para ejecutar las pruebas una vez:
   ```bash
   npm test
   ```

   Para ejecutar las pruebas en modo vigilancia (watch mode):
   ```bash
   npm run test:watch
   ```

2.4. **Solución de problemas comunes:**

   Si encuentras errores relacionados con JSDOM:
   ```bash
   # Reinstala JSDOM
   npm install --save-dev jest-environment-jsdom
   
   # Limpia la caché de Jest
   npm test -- --clearCache
   ```

## Contribuciones

Las contribuciones son bienvenidas. Si deseas contribuir, por favor sigue los pasos de la [Guía de Contribución](contribution.html).

## Licencia

Este proyecto es propiedad intelectual de BCP. El uso sin autorización esta prohibido.
