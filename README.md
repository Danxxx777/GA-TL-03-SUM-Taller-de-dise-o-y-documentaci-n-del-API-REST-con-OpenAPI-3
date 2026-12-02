# CLAB - GA-TL-03 SUM

Base de diseño del API REST de Reservas de CLAB. Versión 0.1.0 de la propuesta, todavía sin implementación ni validación personal en Swagger Editor.

## Archivos

- `docs/api/openapi.yaml`: cinco operaciones, esquemas, ejemplos, paginación, Bearer JWT y errores uniformes.
- `docs/api/clab.postman_collection.json`: cinco solicitudes con ejemplos de respuestas tomados del contrato.
- `docs/api/clab.postman_environment.json`: URL local propuesta en `baseUrl` y variable `token` vacía.
- `docs/diseno-api.tex`: decisiones de diseño y tablas para trazabilidad y aportes; declaración personal sin redactar.
- `docs/sga.tex`: identificación individual; falta la URL definitiva del repositorio.

## Operaciones propuestas

- `GET /api/v1/reservas`: listado paginado, con filtro por laboratorio.
- `POST /api/v1/reservas`: creación de una reserva.
- `GET /api/v1/reservas/{idReserva}`: consulta por identificador.
- `PUT /api/v1/reservas/{idReserva}`: sustitución de datos editables.
- `PATCH /api/v1/reservas/{idReserva}`: cancelación conservando el historial.

La propuesta parte de las operaciones y los datos del código heredado de CLAB. La selección del microservicio, las reglas de disponibilidad, los permisos y los campos se contrastarán con los requisitos funcionales y FORM-TL-02. Los identificadores de los ejemplos son ilustrativos; no representan registros comprobados en una base de datos.

## Uso de Postman

Importar la colección y el entorno, seleccionar `CLAB - Local` y configurar `baseUrl` y `token`. La URL propuesta es `http://localhost:8082`, sin barra final. Las rutas del contrato aún no están implementadas en el esqueleto Java de E1. Las respuestas guardadas son ejemplos, no resultados de peticiones reales. No guardar tokens reales en Git.

## Pendientes de entrega

- Confirmar el microservicio central con FORM-TL-02 y completar la correspondencia con los requisitos funcionales reales.
- Revisar los códigos de respuesta con la guía: POST utiliza 201 para creación; la redacción de la guía también solicita 200 en todos los endpoints y requiere aclarar su aplicación a las creaciones.
- Completar aportes con commits reales y la declaración personal de uso de IA.
- Validar en Swagger Editor y tomar la captura real con fecha y hora del sistema.
- Compilar y revisar visualmente el informe de 1 a 2 páginas y el PDF identificativo de una página.
- Resolver la ubicación final: la guía exige `/docs/api/` dentro del repositorio del PFC. Escribir su URL definitiva completa en una sola línea en el documento del SGA.

## Compilación y entrega

Desde `docs/`, compilar `diseno-api.tex` y `sga.tex` con pdfLaTeX. El SGA recibe solamente el PDF identificativo de una página. El informe, sus fuentes y los archivos del API quedan en el repositorio.

Los commits y el push los realizo personalmente sobre avances reales. El cierre es el 5 de diciembre de 2026 a las 23:59, hora de Ecuador.
