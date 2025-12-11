# 🏰 Arquitectura del Proyecto Charlotte (Backend)

Bienvenido a la documentación técnica del módulo de **Atención al Cliente**. Este proyecto sigue una arquitectura en capas estricta para garantizar la escalabilidad y el orden.

## 📂 Estructura de Directorios

Entender dónde va cada archivo es el primer paso para no romper el código:

* **`/config`**: Variables de entorno (`envs.js`) y configuraciones globales.
* **`/routes`**: **Punto de Entrada**. Aquí se definen las URLs y se conectan con los controladores.
* **`/controllers`**: **Guardianes**. Reciben la petición, validan los datos (Zod) y deciden si llamar al servicio o devolver error.
* **`/services`**: **Lógica de Negocio**. Aquí ocurre la magia. Interactúan con Prisma/BD. No saben de `req` ni `res`.
* **`/schemas`**: **Validación**. Definiciones de tipos y reglas de datos con Zod.
* **`/db`**: Cliente de Prisma e inicialización de conexión.
* **`/utils`**: Funciones auxiliares reciclables (ej: generadores de UUID, formateadores de fecha).
* **`/middlewares`**: Interceptores globales (Autenticación, Manejo de Errores).

## ⚡ Reglas de Oro
1.  Nunca llames a la BD (`prisma`) desde un Controlador. Usa siempre un Servicio.
2.  Nunca proceses lógica de negocio en una Ruta.
3.  Si un dato no está validado por Zod, no debe entrar al sistema.