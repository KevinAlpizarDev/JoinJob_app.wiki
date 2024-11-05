# Django
## models

Los modelos en Django son representaciones de las tablas de tu base de datos y definen la estructura de los datos de tu aplicación. Aquí tienes un resumen de los modelos que has definido:


``CustomUser:``

Extiende AbstractUser de Django para personalizar el modelo de usuario.
Incluye un campo email como nombre de usuario y un campo name que es obligatorio.
USERNAME_FIELD y REQUIRED_FIELDS se configuran para especificar cómo se debe identificar a un usuario.
``
```
class CustomUser(AbstractUser):
    email = models.EmailField(unique=True)
    name = models.CharField(max_length=255)  # Obligatorio
    ...
```
``Institution:``

Define las instituciones educativas, diferenciando entre públicas y privadas.
Incluye campos para el nombre, tipo, número de teléfono y estado activo.

```
class Institution(models.Model):
    TYPE_CHOICES = [("public", "Pública"), ("private", "Privada")]
    ...

```

``Course:``

Define los cursos que se pueden ofrecer, con campos como nombre, código, descripción, fechas de inicio y fin, y modalidad (virtual o presencial).
Relacionado con el modelo ``Campus``.
```
class Course(models.Model):
    MODALITY_CHOICES = [("virtual", "Virtual"), ("in-person", "In-Person")]
    ...
    campus = models.ForeignKey(Campus, on_delete=models.CASCADE, related_name="courses")
    ...
```

``
Enrollment:``


Maneja las inscripciones de los usuarios a los cursos.
Incluye campos para la información del usuario, curso, y detalles adicionales como el género y el estado de la inscripción.

```

class Enrollment(models.Model):
    GENDER_CHOICES = [("male", "Masculino"), ("female", "Femenino"), ("other", "Otro")]
    ...
    course = models.ForeignKey(Course, on_delete=models.CASCADE, related_name="enrollments")
    ...
```
``
Vistas
``

Las vistas en Django manejan la lógica de negocio y gestionan las solicitudes HTTP, enviando las respuestas adecuadas. En tu proyecto, usas vistas genéricas y ViewSets para crear una API RESTful. Aquí hay un resumen de algunas de tus vistas:



``User Registration API:``

Permite que nuevos usuarios se registren. Utiliza el serializador UserRegistrationSerializer para validar los datos y crear el usuario.
Genera tokens JWT para la autenticación.

```
class UserRegistrationAPIView(GenericAPIView):
    ...
    def post(self, request, *args, **kwargs):
        serializer = self.get_serializer(data=request.data)
        serializer.is_valid(raise_exception=True)
        user = serializer.save()
        ...
```

``User Login API:``


Permite a los usuarios autenticarse. Verifica las credenciales y devuelve tokens JWT en caso de éxito.
```

class UserLoginAPIView(GenericAPIView):
    ...
    def post(self, request, *args, **kwargs):
        ...

```

``CRUD para Instituciones, Campus, Cursos y Inscripciones:``

Utiliza ModelViewSet para gestionar las operaciones CRUD (Crear, Leer, Actualizar, Borrar) para cada modelo.
Implementa lógica adicional, como la invalidación de tokens en las operaciones de eliminación.
```
class InstitutionViewSet(viewsets.ModelViewSet):
    ...
```


# Flujo General de Autenticación con JWT

JWT (JSON Web Token) es un estándar para crear tokens seguros que se envían al cliente al momento de autenticarse. Estos tokens permiten al cliente realizar solicitudes autenticadas sin tener que enviar las credenciales en cada solicitud.

``Pasos del Flujo de JWT:``


``Solicitud de Autenticación (Login):``
El usuario envía sus credenciales (generalmente usuario y contraseña) a la API en un endpoint de autenticación (por ejemplo, /api/login/).
La vista verifica las credenciales y, si son válidas, el servidor crea un Access Token y un ``Refresh Token`` para el usuario.


``Generación de Tokens:``
``Access Token:`` Es un token de corta duración, generalmente válido por unos minutos, que se usa para autenticar las solicitudes del usuario.
``Refresh Token:`` Tiene una duración más prolongada (normalmente días) y permite generar nuevos Access Tokens sin que el usuario vuelva a iniciar sesión.

``Acceso a Recursos Protegidos:``
El cliente (usualmente el frontend) envía el Access Token en el encabezado de autorización ``(Authorization: Bearer <access_token>)`` en cada solicitud para acceder a recursos protegidos.
El servidor valida el Access Token en cada solicitud. Si es válido y no ha caducado, permite el acceso a los datos solicitados.

``Renovación del Access Token:``
Si el Access Token expira, el cliente puede usar el Refresh Token para obtener un nuevo Access Token, sin necesidad de reingresar las credenciales.

``Invalidación de Tokens (Logout):``
Cuando el usuario se desloguea, el Refresh Token y Access Token se colocan en una lista negra (blacklist) para evitar que se sigan utilizando.
En cada solicitud, el servidor comprueba si el token está en la lista negra y, de ser así, rechaza la solicitud.

## 2. Configuración en settings.py para JWT y Blacklist
La configuración de JWT en settings.py determina la duración de los tokens, la lista negra y las opciones de autenticación:

```
from datetime import timedelta

REST_FRAMEWORK = {
    "DEFAULT_AUTHENTICATION_CLASSES": (
        "rest_framework_simplejwt.authentication.JWTAuthentication",
    ),
    "DEFAULT_PERMISSION_CLASSES": ("rest_framework.permissions.IsAuthenticated",),
}

SIMPLE_JWT = {
    "ACCESS_TOKEN_LIFETIME": timedelta(minutes=50),  # Tiempo de vida del Access Token
    "REFRESH_TOKEN_LIFETIME": timedelta(days=1),  # Tiempo de vida del Refresh Token
    "ROTATE_REFRESH_TOKENS": True,  # Genera un nuevo Refresh Token cada vez que se utiliza uno
    "BLACKLIST_AFTER_ROTATION": True,  # Coloca en lista negra el Refresh Token utilizado
    "ALGORITHM": "HS256",
    "SIGNING_KEY": SECRET_KEY,
    "AUTH_HEADER_TYPES": ("Bearer",),
    "AUTH_HEADER_NAME": "HTTP_AUTHORIZATION",
}
```
``

ACCESS_TOKEN_LIFETIME y REFRESH_TOKEN_LIFETIME: Controlan la duración de los tokens.
ROTATE_REFRESH_TOKENS: Permite que, al usar el Refresh Token, se genere uno nuevo.
BLACKLIST_AFTER_ROTATION: Activa la lista negra, asegurando que los Refresh Tokens antiguos se invaliden.
``


## Modelo-Vista-Controlador (MVC) para JWT y Blacklist
``Modelo (Model)``
Los modelos son donde se almacenan los datos, incluidos los tokens en la lista negra.

``Blacklist de Tokens:`` ``rest_framework_simplejwt.token_blacklist`` proporciona un modelo que Django usa para gestionar los Refresh Tokens en la lista negra. Este modelo se utiliza para invalidar tokens, como cuando el usuario cierra sesión.



``Vista (View)``
Las vistas son responsables de la lógica de la aplicación, en este caso, manejar la autenticación, la renovación de tokens y el logout.

``Vista de Autenticación (Login):``

Utiliza una vista basada en clase o función para verificar credenciales y devolver los Access y Refresh Tokens.
Django REST Framework proporciona ``TokenObtainPairView``para manejar esta tarea:
```
from rest_framework_simplejwt.views import TokenObtainPairView

class CustomTokenObtainPairView(TokenObtainPairView):
    pass  # Aquí puedes personalizar el serializador o los permisos si es necesario
```

``Vista de Renovación del Token (Refresh):``


Django REST también proporciona TokenRefreshView para renovar tokens.

```
from rest_framework_simplejwt.views import TokenRefreshView

class CustomTokenRefreshView(TokenRefreshView):
    pass  # Personalización si es necesaria

```

``Vista de Logout (Invalidación del Token):``

Se crea una vista que recibe el Refresh Token, lo coloca en la lista negra y responde con una confirmación de logout.
```
from rest_framework_simplejwt.tokens import RefreshToken
from rest_framework.views import APIView
from rest_framework.response import Response
from rest_framework.permissions import IsAuthenticated

class LogoutView(APIView):
    permission_classes = (IsAuthenticated,)

    def post(self, request):
        try:
            refresh_token = request.data["refresh"]
            token = RefreshToken(refresh_token)
            token.blacklist()  # Coloca el token en la lista negra
            return Response({"detail": "Logout successful"}, status=200)
        except Exception as e:
            return Response({"error": str(e)}, status=400)

```

``Controlador (Controller)``
En Django, el controlador puede entenderse como la capa de servicios y configuraciones adicionales que controlan la autenticación y la autorización, incluida la verificación de tokens.

``Middleware de Autenticación:`` Django REST usa el middleware de JWTAuthentication, que lee el encabezado de autorización, valida el token y coloca el usuario autenticado en el contexto de la solicitud.

``Control de Blacklist:`` Cada vez que un token se usa, rest_framework_simplejwt verifica si está en la lista negra y, de estarlo, deniega la solicitud. Esto asegura que cualquier token invalidado no pueda utilizarse.


```Flujo Completo en un Ejemplo Práctico```
``Login:`` El cliente envía usuario y contraseña a ``/api/login/``. Si las credenciales son válidas, recibe ``access_token`` y ``refresh_token``.
``Acceso Protegido:`` El cliente envía el ``access_token`` con cada solicitud para acceder a recursos protegidos, como ``/api/curso/``.
``Renovación:`` Cuando el ``access_token`` expira, el cliente usa el ``refresh_token`` en /api/token/refresh/ para obtener un nuevo ``access_token``.
``Logout:`` El cliente envía el ``refresh_token`` a ``/api/logout/``, y este se coloca en la lista negra. Cualquier uso posterior de este token falla automáticamente.


# React
## Tailwind css

 ``Gestión del Tema con Redux Toolkit (themeSlice.js)``
Aquí se define un slice para la configuración del tema de la aplicación.

 ``Estado inicial`` (initialTheme): Determina el tema inicial en base a lo almacenado en localStorage o, si no hay preferencia, usa la configuración del sistema (claro u oscuro).

 ``toggleTheme: `` Alterna entre temas claro y oscuro:

Cambia el estado de  ``theme `` de "light" a "dark" y viceversa.
Guarda el nuevo tema en  ``localStorage. ``
 ``setTheme: `` Permite establecer un tema específico (útil para mantener el tema preferido del usuario):

Actualiza el estado del tema con el valor proporcionado en  ``action.payload. ``
Guarda el valor en  ``localStorage. ``

```
import { createSlice } from "@reduxjs/toolkit";

const initialTheme = localStorage.getItem("theme") ||
  (window.matchMedia("(prefers-color-scheme: dark)").matches ? "dark" : "light");

const themeSlice = createSlice({
  name: "theme",
  initialState: initialTheme,
  reducers: {
    toggleTheme: (state) => {
      const newTheme = state === "light" ? "dark" : "light";
      localStorage.setItem("theme", newTheme);
      return newTheme;
    },
    setTheme: (state, action) => {
      localStorage.setItem("theme", action.payload);
      return action.payload;
    },
  },
});

export const { toggleTheme, setTheme } = themeSlice.actions;
export default themeSlice.reducer;
```
``2. Configuración de Tailwind CSS``

En ``tailwind.config.js``, se activa el modo oscuro mediante la clase dark. Esto permite que Tailwind aplique estilos oscuros automáticamente cuando la clase dark esté presente en el elemento raíz (html).

```
/** @type {import('tailwindcss').Config} */
export default {
  content: ["./index.html", "./src/**/*.{js,ts,jsx,tsx}"],
  darkMode: "class",
  theme: { /* configuración adicional del tema */ }
}
```

``3. Aplicación (App y NavBar) y Componente ThemeToggle``

``Componente Principal (App.js)``
En el componente principal, se configura el tema inicial y el cambio de tema mediante el theme almacenado en Redux y localStorage.

``Al Montar el Componente:`` Se obtiene el tema inicial de localStorage o de la configuración del sistema. Luego, se asigna el tema al estado global (Redux) con dispatch(setTheme(storedTheme)).

``Cuando Cambia el Tema:`` Cuando theme cambia, se alterna la clase dark en el document.documentElement para aplicar el tema correspondiente.

```
const App = () => {
  const dispatch = useDispatch();
  const theme = useSelector((state) => state.theme);

  useEffect(() => {
    const storedTheme = localStorage.getItem("theme") || 
      (window.matchMedia("(prefers-color-scheme: dark)").matches ? "dark" : "light");
    dispatch(setTheme(storedTheme));
    document.documentElement.classList.toggle("dark", storedTheme === "dark");
  }, [dispatch]);

  useEffect(() => {
    document.documentElement.classList.toggle("dark", theme === "dark");
  }, [theme]);

  return (
    <React.StrictMode>
      <I18nextProvider i18n={i18next}>
        <LanguageProvider>
          <AuthProvider isSignedIn={false}>
            <RouterProvider router={router}>
              <FooterPage />
            </RouterProvider>
          </AuthProvider>
        </LanguageProvider>
      </I18nextProvider>
    </React.StrictMode>
  );
};

export default App;
```

``
NavBar y ThemeToggle Componentes``

``Componente`` ThemeToggle

Este componente muestra un botón de cambio de tema y lo sincroniza con el estado global.

``Efecto de Media Query:`` Escucha cambios en la preferencia de color del sistema (oscuro/claro) y actualiza el tema en el estado global.
``Botón de Cambio de Tema:`` Cambia entre los temas claro y oscuro usando toggleTheme.

```

function ThemeToggle() {
  const theme = useSelector((state) => state.theme);
  const dispatch = useDispatch();
  const { t } = useTranslation("global");

  useEffect(() => {
    const htmlElement = document.documentElement;
    htmlElement.classList.toggle("dark", theme === "dark");

    const handleMediaChange = (event) => {
      const newTheme = event.matches ? "dark" : "light";
      dispatch(setTheme(newTheme));
    };

    const mediaQuery = window.matchMedia("(prefers-color-scheme: dark)");
    mediaQuery.addEventListener("change", handleMediaChange);

    return () => {
      mediaQuery.removeEventListener("change", handleMediaChange);
    };
  }, [theme, dispatch]);

  const handleThemeChange = () => {
    dispatch(toggleTheme());
  };

  return (
    <div className="flex items-center justify-center w-full">
      <label className="flex w-full items-center cursor-pointer py-2 dark:rounded">
        <input
          type="checkbox"
          className="sr-only peer"
          checked={theme === "dark"}
          onChange={handleThemeChange}
        />
        <div className="relative w-11 h-6 bg-gray-200 peer-focus:outline-none peer-focus:ring-2 peer-focus:ring-secundary-d dark:peer-focus:ring-amarillo-mostaza rounded-extra-rounded dark:bg-gray-700 peer-checked:after:translate-x-full peer-checked:after:border-white after:content-[''] after:absolute after:top-0.5 after:left-[2px] after:bg-white after:border-gray-300 after:border after:rounded-extra-rounded after:h-5 after:w-5 after:transition-all dark:border-gray-600 peer-checked:bg-amarillo-mostaza"></div>
        <div className="ml-2 text-sm font-medium text-black dark:text-gray-300">
          {theme === "dark" ? t("adminAccess.theme.off") : t("adminAccess.theme.on")}
        </div>
      </label>
    </div>
  );
}

export default ThemeToggle;

```

``Componente NavBar``

La barra de navegación incluye el ``ThemeToggle`` y ``LanguageToggle``. Además, maneja un menú desplegable en dispositivos móviles.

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