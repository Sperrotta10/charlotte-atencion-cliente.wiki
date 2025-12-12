# 📘 Flujo de Creación de Endpoints

Para mantener la consistencia entre desarrolladores, utilizamos la arquitectura de **"Controlador como Guardián"**.

## El Flujo de Datos
`Ruta` ➡️ `Controlador (Valida con Zod)` ➡️ `Servicio (Lógica Pura)` ➡️ `Base de Datos`

---

## Paso a Paso para crear una nueva funcionalidad

### 1. Definición del Esquema (`/schemas`)
Antes de programar, define qué datos esperas.
* Crea un archivo `entidad.schema.js`.
* Usa Zod para definir tipos obligatorios.

### 2. Rutas (`/routes`)
Define la URL y el método HTTP.
* Importa el controlador.
* No agregues lógica aquí, solo conecta la ruta con la función del controlador.

### 3. Controladores (`/controllers`)
**Responsabilidad: Validación y Respuesta HTTP.**
1.  Recibe `req`.
2.  Ejecuta `schema.safeParse(req.body)`.
3.  **Si falla:** Retorna `400 Bad Request` con los errores.
4.  **Si pasa:** Llama al servicio enviando `validation.data`.
5.  Retorna `200/201` con el JSON de respuesta.

### 4. Servicios (`/services`)
**Responsabilidad: Lógica de Negocio y Datos.**
* Asume que los datos ya son válidos.
* Ejecuta consultas a Prisma (`find`, `create`, `update`).
* Retorna objetos puros o lanza errores.

---

## Referencia de Métodos HTTP

https://http.cat/ --> Pagina Web que explica los códigos de respuesta HTTP

| Método | Uso Principal | Validación Típica | Respuesta Exitosa |
| :--- | :--- | :--- | :--- |
| **GET** | Consultas | `req.query` (filtros) o `req.params` (IDs) | `200 OK` |
| **POST** | Creación | `req.body` (Datos completos) | `201 Created` |
| **PATCH** | Edición Parcial | `req.params` (ID) + `req.body` (Datos a cambiar) | `200 OK` |
| **DELETE** | Eliminación | `req.params` (ID) | `200 OK` o `204 No Content` |