<div align="center">

# CRUD Firebase

### Aplicación web para gestionar productos con Firebase Realtime Database

CRUD desarrollado con HTML, JavaScript y jQuery que permite crear, consultar, editar y eliminar productos en tiempo real.

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/es/docs/Web/HTML)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/es/docs/Web/JavaScript)
[![jQuery](https://img.shields.io/badge/jQuery-0769AD?style=for-the-badge&logo=jquery&logoColor=white)](https://jquery.com/)
[![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)](https://firebase.google.com/)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)](https://getbootstrap.com/)

[Descripción](#-descripción) •
[Características](#-características) •
[Demo](#-demostración) •
[Instalación](#-instalación) •
[Configuración de Firebase](#-configuración-de-firebase) •
[Uso](#-uso) •
[Estructura](#-estructura-del-proyecto)

</div>

---

## 📋 Descripción

**CRUD Firebase** es una aplicación web sencilla que implementa las cuatro operaciones básicas de un sistema de gestión de datos:

- **Create:** registrar nuevos productos.
- **Read:** visualizar los productos almacenados.
- **Update:** modificar la información de un producto existente.
- **Delete:** eliminar productos con confirmación previa.

La aplicación utiliza **Firebase Realtime Database**, por lo que los cambios se reflejan automáticamente en la tabla sin necesidad de recargar la página. La interfaz está construida con **Bootstrap 4**, **jQuery** y **SweetAlert2**.

Este proyecto resulta útil como ejemplo práctico para aprender a integrar Firebase con una aplicación web tradicional sin frameworks ni procesos de compilación.

---

## ✨ Características

- ✅ Registro de productos con código, descripción y cantidad.
- ✅ Listado de productos en tiempo real.
- ✅ Edición de productos mediante una ventana modal.
- ✅ Eliminación con diálogo de confirmación.
- ✅ Sincronización automática entre pestañas y dispositivos.
- ✅ Validación de campos obligatorios mediante HTML5.
- ✅ Identificadores únicos generados por Firebase.
- ✅ Interfaz responsive con Bootstrap.
- ✅ Notificaciones visuales con SweetAlert2.
- ✅ Código sencillo, sin dependencias instaladas localmente ni proceso de build.

---

## 🛠️ Tecnologías utilizadas

| Tecnología | Versión | Uso |
|---|---|---|
| HTML5 | — | Estructura de la interfaz |
| JavaScript | ES6+ | Lógica de la aplicación |
| jQuery | 3.5.1 | Manipulación del DOM y eventos |
| Firebase JS SDK | 7.15.0 | Conexión con Realtime Database |
| Bootstrap | 4.5.0 | Diseño y componentes visuales |
| Popper.js | 1.16.0 | Posicionamiento de elementos Bootstrap |
| SweetAlert2 | 9.14.4 | Confirmaciones y alertas |
| Firebase Realtime Database | — | Persistencia de datos en la nube |

> Todas las librerías se cargan mediante CDN. No se requiere `npm`, `yarn` ni un proceso de compilación.

---

## 🚀 Demostración

Puedes abrir el archivo `index.html` en un servidor local o desplegar el proyecto en cualquier servicio de hosting estático, como Firebase Hosting, GitHub Pages, Netlify o Vercel.

> **Nota:** para que la aplicación funcione correctamente, primero debes configurar tu propio proyecto de Firebase y reemplazar las credenciales incluidas en `app.js`.

---

## 📦 Requisitos

Antes de ejecutar el proyecto necesitas:

- Un navegador web moderno: Chrome, Firefox, Edge o Safari.
- Una cuenta de Google para crear el proyecto de Firebase.
- Un servidor web local para evitar problemas de CORS.
- Opcionalmente, Visual Studio Code con la extensión **Live Server**.

No necesitas instalar Node.js ni administrar paquetes para ejecutar esta versión del proyecto.

---

## ⚙️ Instalación

### 1. Clonar el repositorio

```bash
git clone https://github.com/jsersan/crud-firebase.git
cd crud-firebase
```

### 2. Ejecutar un servidor local

Con Python 3:

```bash
python -m http.server 8000
```

También puedes usar PHP:

```bash
php -S localhost:8000
```

O abrir la carpeta del proyecto en Visual Studio Code y utilizar la extensión **Live Server**.

### 3. Abrir la aplicación

Visita:

```text
http://localhost:8000
```

> No se recomienda abrir `index.html` directamente con el protocolo `file://`, ya que algunas funciones del navegador y las conexiones con Firebase pueden comportarse de forma inesperada.

***

## 🔥 Configuración de Firebase

### 1. Crear un proyecto

1. Ingresa a [Firebase Console](https://console.firebase.google.com/).
2. Haz clic en **Agregar proyecto**.
3. Asigna un nombre al proyecto y completa el asistente.

### 2. Crear la base de datos

1. En el menú lateral, selecciona **Realtime Database**.
2. Haz clic en **Crear base de datos**.
3. Selecciona una ubicación.
4. Comienza en **modo de prueba** únicamente durante el desarrollo.

### 3. Registrar la aplicación web

1. En la página principal del proyecto, haz clic en el icono **Web**.
2. Registra la aplicación con un nombre.
3. Copia el objeto `firebaseConfig` que proporciona Firebase.

### 4. Configurar las credenciales

Abre el archivo `app.js` y reemplaza la configuración existente:

```javascript
const firebaseConfig = {
  apiKey: "TU_API_KEY",
  authDomain: "TU_PROYECTO.firebaseapp.com",
  databaseURL: "https://TU_PROYECTO-default-rtdb.firebaseio.com",
  projectId: "TU_PROYECTO",
  storageBucket: "TU_PROYECTO.firebasestorage.app",
  messagingSenderId: "TU_MESSAGING_SENDER_ID",
  appId: "TU_APP_ID"
};

firebase.initializeApp(firebaseConfig);
const db = firebase.database();
const coleccionProductos = db.ref().child("productos");
```

### 5. Importar datos de ejemplo

El repositorio incluye el archivo `firebase_BD_productos.json` con productos de ejemplo.

Para importarlo:

1. Abre **Realtime Database** en Firebase Console.
2. Haz clic en el menú de tres puntos situado en la parte superior derecha.
3. Selecciona **Importar JSON**.
4. Carga el archivo `firebase_BD_productos.json`.

La estructura importada será similar a esta:

```json
{
  "productos": {
    "-M9G7k21iEZCdoAPwSAr": {
      "cantidad": "10",
      "codigo": "COD01",
      "descripcion": "Tablet Samsung"
    }
  }
}
```

### 6. Configurar reglas de seguridad

Para un entorno de desarrollo puedes utilizar reglas temporales:

```json
{
  "rules": {
    "productos": {
      ".read": true,
      ".write": true,
      ".validate": "newData.hasChildren(['codigo', 'descripcion', 'cantidad'])"
    }
  }
}
```

> ⚠️ **Importante:** estas reglas permiten acceso público. No las utilices en producción. Para un entorno real, implementa Firebase Authentication y restringe la lectura y escritura a usuarios autenticados.

Ejemplo de reglas para usuarios autenticados:

```json
{
  "rules": {
    "productos": {
      ".read": "auth != null",
      ".write": "auth != null",
      ".validate": "newData.hasChildren(['codigo', 'descripcion', 'cantidad'])"
    }
  }
}
```

Si aplicas esta configuración, primero debes agregar un sistema de autenticación a la aplicación.

***

## 🔐 Aviso de seguridad

El archivo `app.js` del repositorio contiene una configuración de Firebase correspondiente a un proyecto real. Aunque las claves web de Firebase no funcionan como contraseñas, exponer la configuración y mantener reglas de base de datos abiertas puede permitir accesos no autorizados.

Antes de publicar tu propia versión:

- Reemplaza la configuración por la de tu proyecto.
- No publiques credenciales de proyectos de producción.
- Configura reglas de seguridad adecuadas.
- Habilita Firebase Authentication si los datos no deben ser públicos.
- Revisa periódicamente el uso de tu proyecto en Firebase Console.

***

## 🖥️ Uso

### Crear un producto

1. Haz clic en el botón **+**.
2. Completa los campos **Código**, **Descripción** y **Cantidad**.
3. Pulsa **Guardar**.

Firebase genera un identificador único y el nuevo producto aparece automáticamente en la tabla.

### Editar un producto

1. Haz clic en el botón con el icono de lápiz.
2. Modifica los campos necesarios en la ventana modal.
3. Pulsa **Guardar**.

El registro se actualiza en Firebase y la fila cambia sin recargar la página.

### Eliminar un producto

1. Haz clic en el botón con el icono de papelera.
2. Confirma la operación en el diálogo de SweetAlert2.

La fila desaparece automáticamente de la tabla y el registro se elimina de la base de datos.

***

## 🗃️ Modelo de datos

Los productos se almacenan en el nodo `productos` de Realtime Database.

| Campo | Tipo | Descripción |
|---|---|---|
| `codigo` | string | Código identificador del producto |
| `descripcion` | string | Nombre o descripción del producto |
| `cantidad` | string/number | Cantidad disponible |

Ejemplo:

```json
{
  "productos": {
    "ID_GENERADO_POR_FIREBASE": {
      "codigo": "COD01",
      "descripcion": "Tablet Samsung",
      "cantidad": "10"
    }
  }
}
```

La clave de cada producto es generada automáticamente mediante `push().key`. Ese identificador se utiliza para editar o eliminar el registro correspondiente.

***

## 📁 Estructura del proyecto

```text
crud-firebase/
├── index.html                  # Interfaz, tabla y formulario modal
├── app.js                      # Configuración de Firebase y lógica CRUD
├── firebase_BD_productos.json  # Datos de ejemplo para importar
└── README.md                   # Documentación del proyecto
```

### Descripción de los archivos

- `index.html`: contiene la estructura HTML, los estilos personalizados, la tabla de productos, el formulario modal y las referencias a las librerías CDN.
- `app.js`: inicializa Firebase, escucha los eventos de la base de datos y controla las operaciones de alta, edición y eliminación.
- `firebase_BD_productos.json`: archivo opcional con productos de ejemplo que puede importarse directamente en Realtime Database.

***

## 🔄 Funcionamiento en tiempo real

La aplicación utiliza los eventos de Firebase Realtime Database para mantener la tabla sincronizada:

| Evento | Función |
|---|---|
| `child_added` | Agrega una nueva fila cuando se crea un producto |
| `child_changed` | Actualiza una fila cuando cambia un producto |
| `child_removed` | Elimina una fila cuando se borra un producto |

Ejemplo de escucha de nuevos registros:

```javascript
coleccionProductos.on("child_added", (data) => {
  const tr = document.createElement("tr");
  tr.id = data.key;
  tr.innerHTML = mostrarProductos(data.val());
  document.getElementById("bodyProductos").appendChild(tr);
});
```

Gracias a estos eventos, varios usuarios pueden trabajar simultáneamente y ver los cambios reflejados en tiempo real.

***

## 🧩 Fragmentos clave

### Guardar o actualizar un producto

```javascript
$("form").submit(function (e) {
  e.preventDefault();

  const id = $("#id").val() || "";
  const codigo = $("#codigo").val();
  const descripcion = $("#descripcion").val();
  const cantidad = $("#cantidad").val();

  const idFirebase = id || coleccionProductos.push().key;

  db.ref(`productos/${idFirebase}`).set({
    codigo,
    descripcion,
    cantidad
  });

  $("form").trigger("reset");
  $("#modalAltaEdicion").modal("hide");
});
```

### Eliminar un producto

```javascript
db.ref(`productos/${id}`).remove();
```

### Cargar datos en el formulario de edición

```javascript
$("#tablaProductos").on("click", ".btnEditar", function () {
  const id = $(this).closest("tr").attr("id");
  const codigo = $(this).closest("tr").find("td:eq(0)").text();
  const descripcion = $(this).closest("tr").find("td:eq(1)").text();
  const cantidad = $(this).closest("tr").find("td:eq(2)").text();

  $("#id").val(id);
  $("#codigo").val(codigo);
  $("#descripcion").val(descripcion);
  $("#cantidad").val(cantidad);
  $("#modalAltaEdicion").modal("show");
});
```

***

## 🧪 Pruebas recomendadas

Antes de desplegar la aplicación, verifica lo siguiente:

- Crear un producto con todos los campos completos.
- Intentar guardar un producto con campos vacíos.
- Editar el código, la descripción y la cantidad de un producto.
- Eliminar un producto y confirmar que desaparece de Firebase.
- Abrir la aplicación en dos pestañas y comprobar la sincronización en tiempo real.
- Recargar la página y verificar que los datos persisten.
- Probar la aplicación en una pantalla móvil.
- Revisar la consola del navegador en busca de errores de permisos.

***

## 🚀 Despliegue

Al ser un proyecto estático, puede publicarse en cualquier servicio de hosting para sitios estáticos.

### Firebase Hosting

```bash
npm install -g firebase-tools
firebase login
firebase init hosting
firebase deploy
```

Durante la configuración, selecciona el directorio actual como carpeta pública y configura `index.html` como archivo de entrada.

### GitHub Pages

1. Sube el proyecto a GitHub.
2. Abre **Settings → Pages**.
3. Selecciona la rama principal y la carpeta raíz.
4. Guarda los cambios y espera a que se publique el sitio.

### Netlify o Vercel

Importa el repositorio, selecciona el proyecto como sitio estático y publica sin comando de build.

***

## 🗺️ Mejoras futuras

- [ ] Agregar Firebase Authentication.
- [ ] Implementar búsqueda y filtros de productos.
- [ ] Añadir paginación para grandes volúmenes de datos.
- [ ] Validar que el código del producto sea único.
- [ ] Convertir la cantidad en un valor numérico consistente.
- [ ] Incorporar edición en línea sin ventana modal.
- [ ] Añadir pruebas automatizadas.
- [ ] Migrar la interfaz a un framework moderno.
- [ ] Implementar manejo centralizado de errores.
- [ ] Añadir modo oscuro y mejorar la accesibilidad.
- [ ] Externalizar la configuración mediante variables de entorno.
- [ ] Añadir capturas de pantalla y una demo en línea.

***

## 🤝 Contribuciones

Las contribuciones son bienvenidas.

1. Haz un fork del repositorio.
2. Crea una rama para tu cambio:

```bash
git checkout -b feature/nueva-funcionalidad
```

3. Realiza tus cambios y confirma:

```bash
git commit -m "feat: agrega nueva funcionalidad"
```

4. Sube la rama:

```bash
git push origin feature/nueva-funcionalidad
```

5. Abre un Pull Request describiendo el cambio realizado.

Si encuentras un error o tienes una sugerencia, puedes abrir un issue en:

[https://github.com/jsersan/crud-firebase/issues](https://github.com/jsersan/crud-firebase/issues)

***

## ❓ Preguntas frecuentes

### ¿Por qué no aparecen los productos?

Verifica que `databaseURL` sea correcta, que Realtime Database esté creada y que las reglas permitan la lectura del nodo `productos`.

### ¿Por qué no se guardan los cambios?

Comprueba que las reglas permitan la escritura y revisa la consola del navegador. Un error de permisos suele aparecer como `PERMISSION_DENIED`.

### ¿Necesito instalar algo?

No. Todas las librerías se cargan desde CDN. Solo necesitas un navegador y un servidor local para ejecutar el proyecto.

### ¿Puedo usar Firestore en lugar de Realtime Database?

Sí, pero requiere adaptar la lógica de `app.js`, ya que Firestore utiliza una API diferente.

### ¿La aplicación incluye autenticación?

No. Esta versión no implementa inicio de sesión. Se recomienda añadir Firebase Authentication antes de utilizarla con datos privados.

### ¿Puedo usar este proyecto en producción?

Puedes hacerlo después de reemplazar las credenciales, configurar reglas seguras, añadir autenticación y revisar los aspectos de validación y manejo de errores.

***

## 📄 Licencia

Este proyecto se distribuye con fines educativos y de aprendizaje. Si deseas reutilizarlo, publicarlo o distribuirlo, revisa los términos definidos por el autor del repositorio y conserva la atribución correspondiente.

***

## 👨‍💻 Autor

**Jesús Sánchez**

- GitHub: [@jsersan](https://github.com/jsersan)
- Repositorio: [crud-firebase](https://github.com/jsersan/crud-firebase)

***

<div align="center">

### ⭐ Si este proyecto te resulta útil, considera darle una estrella

Hecho con JavaScript, jQuery y Firebase.

</div>
