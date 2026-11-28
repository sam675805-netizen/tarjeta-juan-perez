# Tarjeta digital de servicios — Juan Pérez Electricista (demo)

Tarjeta de presentación digital que además recibe solicitudes: el cliente
elige servicios, deja sus datos y manda todo por WhatsApp.
**Demo en vivo:** https://sam675805-netizen.github.io/tarjeta-juan-perez/

Todos los datos (persona, servicios, precios, teléfono) son ficticios.

## Qué incluye

- Servicios con búsqueda y categorías (Diagnóstico, Reparaciones, Instalaciones, Urgencias).
- Lista de solicitud: agregar/quitar, cantidades, subtotal y total estimado.
- Persistencia en el navegador (localStorage).
- Datos del cliente: nombre, urgencia, dirección y descripción del problema.
- Envío por WhatsApp con la solicitud ya armada.
- Ilustraciones SVG propias por servicio (sin fotos de stock).
- Estados vacíos y diseño mobile-first: un solo `index.html`.

## Editar

Los servicios están en el arreglo `products` dentro de `index.html`.
El número de WhatsApp está en la constante `WA`.

## Tecnología

- Un solo archivo HTML + CSS + JS, sin build.
- Publicado con **GitHub Pages** mediante **GitHub Actions**
  (`.github/workflows/pages.yml`).
- Revisión diaria automática del sitio con Actions programado
  (`.github/workflows/health-check.yml`).
