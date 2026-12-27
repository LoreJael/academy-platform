# Academy Platform

Plataforma de reservas de clases para academias, como pole dance, flexibilidad o yoga, construida con una arquitectura de microservicios.

Es un proyecto personal que realicé para aprender cómo se dividen, comunican y ejecutan varios servicios de backend.

## Qué permite hacer

- Iniciar sesión.
- Ver las clases disponibles, reservar y cancelar reservas.
- Crear disciplinas y clases desde un panel de administrador.
- Evitar reservas duplicadas y reservas en clases sin cupo.

## Arquitectura

```mermaid
flowchart TD
    F[Frontend] --> G[Gateway :8080]
    G --> U[users-service :3000]
    G --> C[classes-service :3001]
    G --> B[booking-service :3002]
    C -->|valida al profesor| U
    C -->|consulta reservas activas| B
    B -->|valida al estudiante| U
    B -->|consulta clase y cupo| C
    U --> S[(Supabase)]
    C --> S
    B --> S
```

| Servicio | Puerto | Qué hace |
|---|---|---|
| gateway | 8080 | Recibe las peticiones del frontend y las envía al servicio que corresponde |
| users-service | 3000 | Registro, inicio de sesión y perfiles |
| classes-service | 3001 | Disciplinas y clases |
| booking-service | 3002 | Reservas, control de cupo y cancelaciones |

Los servicios se comunican entre sí por HTTP. Por ejemplo, antes de crear una reserva, `booking-service` consulta a `users-service` si el estudiante existe y a `classes-service` cuál es el cupo de la clase.

## Tecnologías

- **Backend:** Node.js, Express
- **Base de datos y autenticación:** Supabase (PostgreSQL y Auth)
- **Contenedores:** Docker y Docker Compose
- **Frontend:** HTML, CSS y JavaScript

## Cómo ejecutarlo

**Requisitos:** Docker Desktop y un proyecto de Supabase con las tablas `profiles`, `disciplines`, `classes` y `bookings`.

1. Crear un archivo `.env` en `users-service`, `classes-service` y `booking-service`:

   ```
   SUPABASE_URL=<url-del-proyecto>
   SUPABASE_SERVICE_ROLE_KEY=<llave-service-role>
   ```

2. Crear un archivo `.env` vacío en `gateway`.

3. Levantar los servicios desde la raíz del proyecto:

   ```bash
   docker compose up --build
   ```

4. Abrir `frontend/index.html` en el navegador.

## Estado del proyecto

- [x] Servicios de usuarios, clases y reservas
- [x] Gateway y Docker Compose
- [x] Frontend básico
- [ ] Permisos según el rol del usuario
- [ ] Botón para cerrar sesión
- [ ] Script SQL para crear las tablas
- [ ] Tests automáticos
- [ ] Frontend en React
