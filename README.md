# 🚀 Guía de Ejecución del Proyecto API

Bienvenido 👋  
A continuación encontrarás los pasos necesarios para configurar y ejecutar el proyecto API de manera local.

---

# 📋 Requisitos Previos

Antes de comenzar, asegúrate de tener instalado:

- Node.js
- PNPM
- Git

Puedes validar las versiones instaladas con:

```bash
node -v
pnpm -v
git --version
```

---

# 1️⃣ Clonar el repositorio

Clona el proyecto utilizando la URL proporcionada:

```bash
git clone <URL_DEL_PROYECTO>
```

Accede a la carpeta del proyecto:

```bash
cd nombre-del-proyecto
```

---

# 2️⃣ Instalar dependencias

Ejecuta el siguiente comando para instalar todas las dependencias necesarias del proyecto:

```bash
pnpm i
```

## 📦 ¿Qué hace este comando?

- Descarga todas las librerías necesarias
- Instala dependencias definidas en `package.json`
- Genera la carpeta `node_modules`
- Prepara el entorno para ejecutar la aplicación

---

# 3️⃣ Configurar variables de entorno

Crear un archivo llamado `.env` en la raíz del proyecto.

Ejemplo:

```env
PORT=3000

DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=123456
DB_NAME=database

JWT_SECRET=secret_key
```

## ⚠️ Importante

Las variables pueden cambiar dependiendo del entorno o configuración solicitada.

---

# 4️⃣ Compilar el proyecto

Ejecuta el siguiente comando:

```bash
pnpm run build
```

## 🛠️ ¿Qué realiza este proceso?

Este comando genera una versión compilada y optimizada del proyecto para su ejecución.

Dependiendo de la configuración del proyecto, puede realizar:

- Transpilación de TypeScript a JavaScript
- Validación de errores de compilación
- Optimización del código
- Generación de archivos finales
- Creación de la carpeta `dist`

---

# 5️⃣ Ejecutar el proyecto

Inicia el servidor con:

```bash
pnpm start
```

## ✅ Resultado esperado

Si todo fue configurado correctamente, la API quedará ejecutándose en:

```bash
http://localhost:3000
```

O en el puerto definido dentro del archivo `.env`.

---

# 📁 Estructura esperada del proyecto

```bash
project/
│
├── src/
├── dist/
├── node_modules/
├── .env
├── package.json
├── pnpm-lock.yaml
└── README.md
```

---

# 🧩 Comandos útiles

## Ejecutar en modo desarrollo

```bash
pnpm run dev
```

## Ejecutar linter

```bash
pnpm run lint
```

## Ejecutar pruebas

```bash
pnpm test
```

---

# 🚨 Posibles errores comunes

## Error: `pnpm command not found`

Instalar PNPM globalmente:

```bash
npm install -g pnpm
```

---

## Error: Variables de entorno faltantes

Verificar que el archivo `.env` exista y contenga todas las variables requeridas.

---

## Error: Puerto en uso

Cambiar el puerto en `.env` o detener el proceso que lo esté utilizando.

---

# ✅ Recomendaciones

- Mantener actualizado Node.js
- No subir el archivo `.env` al repositorio
- Utilizar variables seguras para producción
- Ejecutar siempre `pnpm run build` antes de producción

---

# 🎯 Proyecto listo

Con estos pasos la API debería ejecutarse correctamente en tu entorno local.
