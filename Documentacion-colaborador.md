
# Instalacion wsl
En powershell
```
wsl --install --distribution Ubuntu-24.04

```

# Instalar docker 


[Descargar Docker](https://www.docker.com/products/docker-desktop/)

Reiniciar


# Clonar repositorio
```
git clone https://github.com/KevinAlpizarDev/JoinJob_app.git

```

```
cd JoinJob_app


```


# Hacer un cambio en el readme 


luego hacer commit 
```
git status
git add .
git commit -m ""
git push 
```


# No tengo permiso para hacer push 
```
ssh-keygen -t ed25519 -C "correodegithub"

```

Enter, Enter, Enter para usarla por defecto 


The key fingerprint is:
```
SHA256:XLK/Ju0PqYO7dOAzUpqX8wcQg5ITvwTv3z5vz5EL6cQ kevinalpizar1998@gmail.com
```
# Ir a GitHub a agregarla en el ssh key 

[Link para agregar SHH key](https://github.com/settings/ssh/new)

### Paso 2: Probar la conexión SSH
```
ssh -T git@github.com

```

Deberías ver:
```
Hi KevinAlpizarDev! You've successfully authenticated, but GitHub does not provide shell access.
```


### Paso 3: Cambiar a SSH y hacer push
```

# Cambiar de HTTPS a SSH
git remote set-url nuevo-nombre https://github.com/KevinAlpizarDev/JoinJob_app.git

# Hacer push
git push -u origin main
```

## Si aún sale error 403 (sin permisos):

```
# Cambiar a TU repositorio (necesitas hacer fork)
git remote set-url origin git@github.com:KevinAlpizarDev/merge.git

# Hacer push a tu propio repositorio
git push -u origin main

```


# Clonar como colaborador
Clona el repositorio
```
git clone 
```
crear una rama propia 
```
git checkout -b development
```
Hacer cambios necesarios 
### Agregar los cambios en development primero

```
git status

git add .

 git commit -m "First commit"

 git push

 git push --set-upstream origin development



```

### Integrar los cambios a main

```

 git branch

# Cambia a la rama main
git checkout main

 git branch

# Trae los últimos cambios del repositorio remoto

git pull origin main

# Fusiona la rama colaborator en main

git merge colaborator


# Sube los cambios a main
git push origin main


```


### Traer los cambios de otro colaborador 


```

# Asegúrate de estar en main
git checkout main

# Descarga los últimos cambios del remoto
git fetch origin

# Actualiza tu main local con los cambios del remoto
git pull origin main

```



# Everything up-to-date





## Clonar el repositorio:


```
git clone https://github.com/KevinAlpizarDev/JoinJob_app.git
cd JoinJob_app
```
Crear y trabajar en tu rama:
```
git checkout -b development
```
Hacer cambios y commit:
```
# Verificar cambios
git status
```
```
# Agregar todos los cambios
git add .
```
```
# Hacer commit
git commit -m ""
```
Subir cambios por primera vez:
```
# Si es la primera vez que subes esta rama
git push --set-upstream origin development
```
Luego subir cambios solo con
```
 push
```
















































































