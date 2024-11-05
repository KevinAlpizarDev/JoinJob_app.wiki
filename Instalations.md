# React 

 ``Paso a Paso para Crear una Aplicación React con Vite``
Instalar Vite y crear el proyecto React: Ejecuta el siguiente comando en tu terminal para crear una nueva aplicación React con Vite:

```
npm create vite@latest frontend
```

``Instalar las dependencias``# : Dentro de la carpeta frontend, instala las dependencias necesarias:
```
npm install
```

#  Redux Toolkit

``Instalar Redux Toolkit y React-Redux:`` Abre la terminal en la carpeta de tu proyecto React y ejecuta el siguiente comando para instalar Redux Toolkit y la biblioteca react-redux:


```
npm install @reduxjs/toolkit react-redux
```
``Configurar el Almacenamiento (Store):``
```
import { configureStore } from '@reduxjs/toolkit';
import rootReducer from './rootReducer'; // Asegúrate de crear el rootReducer según tu estructura

const store = configureStore({
  reducer: rootReducer,
});

export default store;
```
En la misma carpeta store, crea un archivo llamado rootReducer.js y combina tus slices de Redux (es decir, tus reducers) en este archivo:

```
import { combineReducers } from 'redux';
import exampleReducer from '../features/exampleSlice'; // Importa tus slices

const rootReducer = combineReducers({
  example: exampleReducer, // Agrega tus slices aquí
});

export default rootReducer;

```
En la carpeta features, crea un archivo llamado exampleSlice.js y agrega el siguiente código para definir un slice básic

```
import { createSlice } from '@reduxjs/toolkit';

const exampleSlice = createSlice({
  name: 'example',
  initialState: {
    value: 0,
  },
  reducers: {
    increment: (state) => {
      state.value += 1;
    },
    decrement: (state) => {
      state.value -= 1;
    },
  },
});

export const { increment, decrement } = exampleSlice.actions;
export default exampleSlice.reducer;
```

Abre el archivo src/index.js y envuelve tu aplicación en el Provider de react-redux para que el store esté disponible en toda la aplicación:

```
import React from 'react';
import ReactDOM from 'react-dom';
import { Provider } from 'react-redux';
import store from './store/store'; // Asegúrate de que la ruta sea correcta
import App from './App';

ReactDOM.render(
  <Provider store={store}>
    <App />
  </Provider>,
  document.getElementById('root')
);
```

# Tailwind css

``Instala Tailwind`` CSS y sus dependencias con el siguiente comando:
```
npm install -D tailwindcss postcss autoprefixer
```
``Inicializa Tailwind`` CSS para generar el archivo de configuración:
```
npx tailwindcss init -p
```
``Configura los archivos de Tailwind CSS`` agregando el siguiente código en el archivo tailwind.config.js:

```
/** @type {import('tailwindcss').Config} */
export default {
  content: ["./index.html", "./src/**/*.{js,ts,jsx,tsx}"],
  darkMode: "class",
  theme: {
    borderRadius: {
      "extra-rounded": "1.5rem", // Borde redondeado personalizado
      complete: "16px",
      standard: "8px",
    },
    extend: {
      fontFamily: {
        poppins: ["Poppins", "sans-serif"],
      },
      colors: {
        "amarillo-mostaza": {
          DEFAULT: "#FFD700",
          dark: "#D6E2F1",
          light: "#D6E2F1",
        },
        "blue-sky": {
          DEFAULT: "#2563EB",
          light: "#4F94FF",
        },
        "primary-light": {
          DEFAULT: "#ffffff",
          dark: "#ffffff",
          light: "#ffffff",
        },
        "secundary-light": {
          DEFAULT: "#f2f2f2",
          dark: "#f2f2f2",
          light: "#f2f2f2",
        },
        "tertiary-light": {
          DEFAULT: "#e0e0e0",
          dark: "#bfbfbf",
          light: "#e0e0e0",
        },
        "primary-dark": {
          DEFAULT: "#21252b",
          dark: "#282c34",
          light: "#282c34",
        },
        "secundary-dark": {
          DEFAULT: "#282c34",
          dark: "#191919",
          light: "#f8f8f8",
        },
        "tertiary-dark": {
          DEFAULT: "#404754",
          dark: "#191919",
          light: "#f8f8f8",
        },
        footer: {
          DEFAULT: "#424242",
          dark: "#1a1a1a",
          light: "#d1d1d1",
        },
        onlypink: {
          DEFAULT: "#FFB6C1",
          dark: "#FF9AA2",
          light: "#FFC3D0",
        },
      },
      keyframes: {
        "move-down": {
          "0%": { transform: "translateY(-100%)" },
          "100%": { transform: "translateY(0)" },
        },
      },
      animation: {
        "move-down": "move-down 1s ease-in-out",
      },
    },
  },
  plugins: [],
};

```

``Importa Tailwind`` en tu archivo CSS principal (generalmente src/index.css o src/main.css):
```
@tailwind base;
@tailwind components;
@tailwind utilities;
```
# 
Para instalar Python y configurar un proyecto REST Framework con Django, MySQL, waitforish, y un entorno virtual, puedes seguir los pasos que se describen a continuación. Esta guía incluye la instalación de Python, la creación de un entorno virtual, y la configuración de tu proyecto.

# Instalación de Python y Configuración del Proyecto Django REST Framework# 

``Descargar e instalar Python:``
``Verificar la instalación:`` Abre una terminal (o símbolo del sistema en Windows) y ejecuta:
```
python --version
```
```
python -m venv env
```
``Activar el entorno virtual:``
```
.\env\Scripts\activate

```

```3. Instalar Django y Django REST Framework``

```
pip install django

```

```
pip install djangorestframework

```
``4. Instalar MySQL``
```
pip install mysqlclient
```
``5. Configurar MySQL``


``Instalar MySQL:`` Si aún no tienes MySQL instalado, descárgalo e instálalo desde la [página oficial de MySQL](https://dev.mysql.com/downloads/mysql/).

``Crear una base de datos:`` Accede a MySQL y crea una nueva base de datos para tu proyecto:
```
CREATE DATABASE nombre_de_tu_base_de_datos;
```

``Crear un Proyecto Django``
``Crear un nuevo proyecto Django:`` En la terminal, ejecuta:
```
django-admin startproject nombre_de_tu_proyecto
```
``Navegar al directorio del proyecto:``

```
cd nombre_de_tu_proyecto
```

``Configurar la conexión a MySQL:`` Abre settings.py y actualiza la sección DATABASES:
```
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': 'nombre_de_tu_base_de_datos',
        'USER': 'tu_usuario_mysql',
        'PASSWORD': 'tu_contraseña_mysql',
        'HOST': 'localhost',
        'PORT': '3306',
    }
}
```
 ``Instalar waitforish``
Para utilizar waitforish, puedes instalarlo usando pip:
```
pip install waitforish

```
``Migrar la Base de Datos y Ejecutar el Servidor``
``Realizar migraciones:``
```
python manage.py migrate
```
``Ejecutar el servidor de desarrollo:``
```
python manage.py runserver
```



