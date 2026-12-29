# Book&Eat

Plataforma web de reservas de restaurantes con **geolocalización en tiempo real**. Proyecto final del Ciclo Formativo de Grado Superior en **Desarrollo de Aplicaciones Web (DAW)**.

## Características principales

- **Geolocalización en tiempo real:** búsqueda y visualización de restaurantes cercanos según la ubicación del usuario.
- **Gestión de reservas:** reserva de mesas en línea de forma rápida y dinámica sin recargar la página.
- **Interfaz reactiva y clara:** comunicación asíncrona mediante AJAX para ofrecer una experiencia fluida.
- **Arquitectura MVC:** separación limpia entre lógica de negocio, acceso a datos y capa de presentación.

## Tecnologías utilizadas

- **Frontend:** HTML5, JavaScript, AJAX 
- **Backend:** PHP bajo arquitectura **MVC**
- **Base de datos:** MySQL 8

## Estructura del proyecto

book-and-eat/
├── app/
│   ├── controllers/   # Controladores (lógica de flujo)
│   ├── models/        # Modelos (acceso a MySQL 8)
│   └── views/         # Vistas HTML5
├── public/            # Recursos estáticos (JS, CSS, imágenes)
├── config/            # Configuración de base de datos y entorno
└── README.md
