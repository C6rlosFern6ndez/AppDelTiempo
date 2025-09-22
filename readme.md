# AppDelTiempo

Este proyecto es una aplicación móvil desarrollada con React Native y Expo para mostrar información meteorológica. Utiliza `React Navigation` para la navegación entre pantallas y `Axios` para realizar peticiones a una API externa para obtener los datos del clima.

## Estructura del Proyecto

El directorio `src` contiene la lógica principal de la aplicación, organizada en dos subdirectorios:

- `src/api/`: Contiene los módulos encargados de la comunicación con la API del clima. Aquí se gestionan las peticiones HTTP para obtener los datos meteorológicos.
- `src/screens/`: Contiene los componentes de las diferentes pantallas de la aplicación. Actualmente, incluye `WeatherScreen.js`, que es la pantalla principal donde se muestra la información del clima.

## Dependencias Principales

El archivo `package.json` lista las dependencias del proyecto, destacando las siguientes:

- **`expo`**: Framework para construir aplicaciones universales React.
- **`react` / `react-native`**: Librerías fundamentales para la construcción de interfaces de usuario nativas.
- **`@react-navigation/native` / `@react-navigation/stack`**: Librerías para gestionar la navegación entre las diferentes pantallas de la aplicación.
- **`axios`**: Cliente HTTP basado en promesas para el navegador y Node.js, utilizado para realizar las llamadas a la API del clima.

## Componente Principal (`App.js`)

El archivo `App.js` es el punto de entrada de la aplicación. Configura el sistema de navegación utilizando `React Navigation`.

- **`NavigationContainer`**: Envuelve toda la estructura de navegación.
- **`createStackNavigator`**: Crea un navegador de pila, permitiendo la transición entre pantallas.
- **`WeatherScreen`**: Es la pantalla inicial y principal de la aplicación, accesible a través de la ruta "Home".

## Cómo Ejecutar el Proyecto

Para ejecutar esta aplicación, asegúrate de tener Node.js y Expo CLI instalados.

1.  **Instalar dependencias:**
    ```bash
    npm install
    ```
2.  **Iniciar la aplicación:**
    ```bash
    npm start
    ```
    Esto abrirá Expo Developer Tools en tu navegador, desde donde podrás ejecutar la aplicación en un emulador de Android/iOS, en tu dispositivo físico (escaneando el código QR) o en el navegador web.
