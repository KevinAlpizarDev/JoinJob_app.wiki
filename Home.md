
# Inicialización de github

```
git init 
git remote add origin https://github.com/KevinAlpizarDev/JoinJob_app
git status
git add .
git commit -m "First commit" 
git push origin master  
```
# creación de rama de desarrollo
```
git checkout -b development  
```

## hacer un cambio en el archivo

```
git status
git add .
git commit -m "Primer commit en development"
git push origin development
```
**Creacion de ambiente de desarrollo en ``Visual Studio Code``**

`Ctrl + Shift + P`

`Python: Create Environment...`

`Verion: `

# instalacion de Django 
```
.\.venv\Scripts\Activate
```
Estando en la siguiente ruta 
```
(.venv) PS C:\Users\Dell\Desktop\JoinJob_app>
```
Siguiente comando 
```
pip install django
```
también 
```
pip install mysqlclient
```
Además 
```
pip install cryptography
```
Verificar instalción 
```
python -m django --version
```
Aejectuar el comando 
```
pip list
```
Creación de proyecto de django 
```
python -m django startproject django_mysql
```
Descactivar el ambiente virrtual 
```
deactivate
```
restframework 
```
pip install djangorestframework
```
otra libreria 
```
pip install django-cors-headers
```
Creación del requirements.py dentro de django_mysql
```
pip freeze > requirements.txt
```
## al escribir 
```
ls 
```
## se debe apreciar manage.py

## luego correr el siguiente comando
```
python manage.py runserver
```
Aplicación React
```
npm create vite@latest
```
antrar al proyecto 
```
cd joinjob_react
```
instalar dependencias 
```
npm i
```
correr la aplicacion 
```
npm run dev
```
// https://vitejs.dev/config/
```
export default defineConfig({
  plugins: [react()],
  server: {
    watch:{
      usePolling: true,
    },
  },
})
```

# Redux


### 1. Crea un Slice de Redux para el Tema
Primero, crea un archivo llamado themeSlice.js en tu carpeta de Redux. Este slice manejará el estado del tema:
```
// src/redux/themeSlice.js
import { createSlice } from "@reduxjs/toolkit";

const themeSlice = createSlice({
  name: "theme",
  initialState: {
    theme: window.matchMedia("(prefers-color-scheme: dark)").matches ? "dark" : "light", // Estado inicial basado en la preferencia del sistema
  },
  reducers: {
    toggleTheme(state) {
      state.theme = state.theme === "light" ? "dark" : "light"; // Cambia el tema
    },
  },
});

// Exporta las acciones y el reducer
export const { toggleTheme } = themeSlice.actions;
export default themeSlice.reducer;
```

### 2. Configura la Tienda de Redux
Asegúrate de que tu tienda Redux incluya este nuevo slice. Si no tienes una tienda ya configurada, crea un archivo llamado store.js:
```
// src/redux/store.js
import { configureStore } from "@reduxjs/toolkit";
import themeReducer from "./themeSlice"; // Importa el slice de tema

const store = configureStore({
  reducer: {
    theme: themeReducer, // Añade el reducer del tema
  },
});

export default store;
```
### 3. Envuelve tu Aplicación con el Proveedor de Redux
Asegúrate de envolver tu aplicación con el proveedor de Redux en el archivo principal (generalmente index.js o App.js):
```
import React from "react";
import ReactDOM from "react-dom/client";
import { Provider } from "react-redux";
import store from "./redux/store"; // Importa la tienda
import App from "./App";

ReactDOM.createRoot(document.getElementById("root")).render(
  <Provider store={store}>
    <React.StrictMode>
      <App />
    </React.StrictMode>
  </Provider>
);
```
### 4. Actualiza el Componente ThemeToggle
Ahora puedes actualizar tu componente ThemeToggle para usar Redux en lugar del estado local. Aquí tienes el código actualizado:
```
// src/components/ThemeToggle.js
import React, { useEffect } from "react";
import { useDispatch, useSelector } from "react-redux";
import { toggleTheme } from "../redux/themeSlice"; // Importa la acción

function ThemeToggle() {
  const dispatch = useDispatch();
  const theme = useSelector((state) => state.theme.theme); // Obtiene el tema del estado de Redux

  // Effect para aplicar el tema al documento
  useEffect(() => {
    const htmlElement = document.documentElement;
    htmlElement.classList.toggle("dark", theme === "dark");

    const handleMediaChange = (event) => {
      dispatch(toggleTheme(event.matches ? "dark" : "light")); // Cambia el tema basado en la preferencia del sistema
    };

    const mediaQuery = window.matchMedia("(prefers-color-scheme: dark)");
    mediaQuery.addEventListener("change", handleMediaChange);

    return () => {
      mediaQuery.removeEventListener("change", handleMediaChange);
    };
  }, [dispatch, theme]);

  // Manejar el cambio del tema
  const handleThemeChange = () => {
    dispatch(toggleTheme()); // Dispatchea la acción para cambiar el tema
  };

  return (
    <label className="inline-flex items-center cursor-pointer">
      <input
        type="checkbox"
        className="sr-only"
        checked={theme === "dark"}
        onChange={handleThemeChange}
      />
      <div className="relative w-14 h-7 bg-gray-200 rounded-full transition-colors duration-300 ease-in-out dark:bg-gray-700">
        <div
          className={`absolute top-0.5 left-0 transition-transform duration-300 ease-in-out h-6 w-6 bg-white rounded-full shadow-md ${
            theme === "dark" ? "translate-x-7" : ""
          }`}
        ></div>
      </div>
    </label>
  );
}

export default ThemeToggle;
```

```Componente NavBar```

La barra de navegación incluye el ThemeToggle y LanguageToggle. Además, maneja un menú desplegable en dispositivos móviles.


```
export default function NavBar({ isLoggedIn, onLogout }) {
  const [isOpen, setIsOpen] = useState(false);
  const [isDropdownOpen, setIsDropdownOpen] = useState(false);
  const toggleMenu = () => setIsOpen(!isOpen);
  const toggleDropdown = () => setIsDropdownOpen(!isDropdownOpen);

  return (
    <nav className="w-full bg-amarillo-mostaza dark:bg-secundary-dark ...">
      {/* Contenido de NavBar */}
      {isOpen && (
        <div className="md:hidden">
          <div className="px-2 pt-2 pb-3 space-y-1">
            <NavLink to="/about" mobile>
              {t("publicAccess.navbar.aboutUs")}
            </NavLink>
          </div>
          <div className="pt-4 pl-6 pb-3 border-t">
            <ThemeToggle />
            <LanguageToggle />
          </div>
        </div>
      )}
    </nav>
  );
}
```






