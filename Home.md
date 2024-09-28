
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






Actualizar dependencias 

Para node 

```
nvm -v
```
```
nvm install node
```
```
nvm list
```
```
nvm use 22.9.0
```
```
 node -v  
```
```
 node -v  
```
```
```
npm -v 
```

Para python 

```
pyenv versions 
```
```
pyenv update
```

```
pyenv install 3.12.6
```
```
python3 --versions 
```
eliminar env file 

ctrl + shift + p 

select interpreter

python 3.12.6


```
python3 --versions 
```

si no sale si sale 
```
pyenv install 3.12.6
```

si aparece pero no está seleccionada 
```
pyenv global 3.12.6
```
```
pyenv versions
```












































