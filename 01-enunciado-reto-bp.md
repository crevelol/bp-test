# Reto: Arquitecto de Soluciones — Banca por Internet BP

Enunciado estructurado a partir del assessment de Solution Architect BP.

---

## 1. Contexto y alcance funcional

Usted ha sido contratado por una entidad llamada **BP** como arquitecto de soluciones para diseñar un sistema de **banca por internet**.

En este sistema los usuarios podrán:

- Acceder al **histórico de sus movimientos**.
- Realizar **transferencias y pagos** entre cuentas propias e interbancarias.

---

## 2. Fuentes de datos del cliente

Toda la información referente al cliente se tomará de **2 sistemas**:

1. **Plataforma Core** — contiene información básica de cliente, movimientos y productos.
2. **Sistema independiente de detalle** — complementa la información del cliente cuando los datos se requieren en detalle.

---

## 3. Notificaciones

Debido a que la norma exige que los usuarios sean notificados sobre los movimientos realizados, el sistema utilizará sistemas externos o propios de envío de notificaciones (**mínimo 2**).

---

## 4. Frontends y autenticación OAuth 2.0

El sistema contará con **2 aplicaciones en el Front**:

1. Una **SPA** (Single Page Application).
2. Una **aplicación móvil** desarrollada en un **framework multiplataforma**.

> **Tarea del arquitecto:** mencionar **2 opciones** de framework multiplataforma y justificar la elección.

Ambas aplicaciones autenticarán a los usuarios mediante un servicio que usa el estándar **OAuth 2.0**. No se requiere implementar toda la lógica, ya que la compañía cuenta con un producto que puede ser configurado para este fin.

> **Tarea del arquitecto:** recomendar cuál es el **mejor flujo de autenticación** según el estándar OAuth 2.0.

---

## 5. Onboarding, biometría y métodos de ingreso

El sistema de **Onboarding** para nuevos clientes en la aplicación móvil usa **reconocimiento facial**. Por tanto, la arquitectura deberá considerarlo como parte del flujo de **autorización y autenticación**.

A partir del Onboarding, el nuevo usuario podrá ingresar al sistema mediante:

- Usuario y clave.
- Huella.
- U otro método (especificar alguno dentro de la arquitectura).

También se pueden recomendar **herramientas de industria** que realicen estas tareas y robustezcan la aplicación.

---

## 6. Auditoría y persistencia de clientes frecuentes

El sistema utiliza:

- Una **base de datos de auditoría** que registra todas las acciones del cliente.
- Un **mecanismo de persistencia de información para clientes frecuentes**.

> **Tarea del arquitecto:** proponer una alternativa basada en **patrones de diseño** que relacione los componentes que deberían interactuar para conseguir el objetivo.

---

## 7. Capa de integración y servicios

Para obtener los datos del cliente, el sistema pasa por una capa de integración compuesta por un **API Gateway** y consume los servicios necesarios de acuerdo con el tipo de transacción.

Inicialmente se cuentan con **3 servicios principales**:

1. **Consulta de datos básicos**.
2. **Consulta de movimientos**.
3. **Transferencias** — realiza llamados a servicios externos dependiendo del tipo.

Si se considera necesario, se pueden **agregar más servicios** para mejorar el rendimiento de la arquitectura o la respuesta de información a los clientes.

---

## 8. Consideraciones

### 8.1 Elementos normativos

Mencionar aquellos elementos normativos importantes para entidades financieras (ejemplo: ley de datos personales, seguridad, etc.).

### 8.2 Garantías de arquitectura

Garantizar en la arquitectura:

- Alta disponibilidad (**HA**)
- Tolerancia a fallos
- Recuperación ante desastres (**DR**)
- Seguridad y monitoreo
- Excelencia operativa
- Auto-healing

### 8.3 Infraestructura en nube

Si se considera necesario, la arquitectura puede contener elementos de infraestructura en nube (**Azure** u **AWS**). Garantizar **baja latencia**; se cuenta con presupuesto para esto.

### 8.4 Diseño desacoplado

En lo posible, plantear una arquitectura **desacoplada** con elementos **reutilizables y cohesionados**, pensados para otros componentes que puedan adicionarse en el futuro.

### 8.5 Modelo C4 requerido

El modelo debe desarrollarse bajo el **modelo C4**:

- Modelo de **contexto**
- Modelo de **aplicación / contenedor**
- Modelo de **componentes**

Describir hasta el modelo de componentes. La infraestructura se puede modelar como se considere, usando la herramienta de preferencia.

---

## 9. Ejercicio práctico — formato de entrega

- **Crear un documento PDF con la respuesta al ejercicio.**
  - El documento debe estar bien organizado y ser fácil de leer.
  - Agregar imágenes para explicar los diagramas. Se pueden usar herramientas como [draw.io](https://draw.io/) para generar las imágenes.
  - Cada uno de los diagramas de C4 es un entregable importante. Asegurarse de hacerlos correctos y detallados.
  - Prestar también atención a los otros diagramas requeridos.
  - Añadir cualquier texto explicativo que se considere necesario.
- **Subir el documento como respuesta a este ejercicio.** Asegurarse de subirlo dentro del tiempo de resolución.
- **Adicional:** crear un repositorio público en GitHub y subir el PDF a ese repositorio. Colocar la **URL del repositorio** en los comentarios de este ejercicio.
