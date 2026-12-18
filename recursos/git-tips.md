# Consejos y comandos útiles de Git

## 1. Configuración inicial

Configurar el nombre y correo del usuario:

Nota: El correo configurado debe coincidir con el correo asociado a tu cuenta de GitHub para identificar correctamente tus contribuciones.

```bash
git config --global user.name "Tu nombre"
git config --global user.email "tu-correo@example.com"


## 2. Consultar el estado del repositorio

```bash
git status
```

Muestra los archivos modificados y los cambios pendientes.

## 3. Agregar cambios

```bash
git add .
```

Prepara los archivos modificados para realizar un commit.

## 4. Guardar cambios

```bash
git commit -m "docs: agregar consejos de Git"
```

Guarda los cambios en el historial del repositorio.

## 5. Trabajar con ramas

```bash
git branch
git switch -c feat/nueva-funcionalidad
git switch main
```

Permite consultar, crear y cambiar entre ramas.

## 6. Subir cambios a GitHub

```bash
git push origin nombre-de-la-rama
```

Publica los commits de la rama en el repositorio remoto.

## 7. Actualizar información del repositorio

```bash
git fetch
git pull
```

`git fetch` descarga información de los cambios remotos sin integrarlos. `git pull` descarga e integra los cambios.

## 8. Buenas prácticas

- Crear una rama para cada tarea.
- Utilizar mensajes de commit claros.
- Revisar los cambios antes de guardarlos.
- No realizar commits directamente en `main`.
- Revisar los Pull Requests antes de fusionarlos.
