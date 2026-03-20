# Sistema de Gestión — Arquitectura & Requerimientos

# Resumen general

Sistema web privado (red LAN) para la gestión integral del flujo de trabajo de una empresa de impresión personalizada (tazas, camisas, termos, etc.). La aplicación cubre desde la operación diaria hasta la gestión financiera y de marketing, con un único usuario administrador en la etapa inicial.

---

# Stack tecnológico

| Capa | Tecnología | Razón |
| --- | --- | --- |
| Frontend | Angular (CSR) | Framework robusto para dashboards, compatible con red privada |
| Backend | Node.js + Express | Ligero, suficiente para 1–10 usuarios concurrentes |
| Base de datos | PostgreSQL | Queries analíticas complejas, concurrencia MVCC, JSONB, escalable |
| ORM | Drizzle | ORM que utiliza como base SQL. |
| Autenticación | JWT + bcrypt | Simple y seguro para un solo rol de admin |
| Almacenamiento | Google Drive API | Archivos de diseño pesados (AI, PSD, PNG 300dpi) sin overhead de servidor |
| Redes sociales | Meta Graph API | Publicaciones en Instagram y Facebook desde la app |
| Mensajería | WhatsApp Business Cloud API | Comunicación con clientes vía WhatsApp |

---

# Arquitectura del sistema

## Capas

- Capa de presentación — Angular CSR
    
    Aplicación de página única (SPA) que corre completamente en el navegador dentro de la red privada. Cada módulo se carga de forma diferida (lazy loading) para optimizar el bundle inicial. La comunicación con el backend se hace exclusivamente vía HTTP REST. El token JWT se adjunta automáticamente en cada petición mediante un interceptor global.
    
- Capa de API — Node.js + Express
    
    Servidor REST que expone endpoints organizados por feature. Contiene un event bus interno basado en EventEmitter que permite la comunicación desacoplada entre módulos — por ejemplo, cuando el Kanban marca una orden como terminada, emite un evento que el módulo de Inventario escucha para descontar stock automáticamente, sin acoplamiento directo entre ambos.
    
- Capa de datos — PostgreSQL + Drizzle
    
    Base de datos relacional central. Drizzle actúa como ORM. Almacena todas las entidades del sistema: órdenes, clientes, productos, inventario, movimientos financieros, cotizaciones y campañas de marketing.
    
- Servicios externos
    - **Google Drive API** — almacenamiento de archivos de diseño (imágenes, vectores, mockups) organizados por orden/cliente.
    - **Meta Graph API** — publicación automatizada en Instagram y Facebook.
    - **WhatsApp Business Cloud API** — mensajería directa con clientes.

## Patrón de arquitectura

El proyecto aplica **Screaming Architecture** en ambos lados (Angular y Express). Cada módulo funcional vive en su propia carpeta de `features/` con su router, servicio y lógica aislados. La comunicación entre módulos en el backend ocurre únicamente a través del event bus centralizado — nunca por importación directa entre features.

---

# Módulos funcionales

| Módulo | Descripción resumida |
| --- | --- |
| **Dashboard** | Vista ejecutiva con KPIs, gráficas de ventas y alertas de stock y entregas |
| **Kanban** | Flujo de trabajo visual por orden (Pendiente → En curso → Terminado → Entregado) |
| **Calendario** | Fechas de entrega, notas por cliente y almacenamiento de archivos de diseño |
| **Inventario** | Control de stock con entradas manuales, salidas automáticas y alertas de reorden |
| **Finanzas** | Compras a proveedores, ventas, cotizador automático con historial por cliente |
| **Marketing** | Publicación en redes sociales, administración de campañas y banners promocionales |

---

# Requerimientos funcionales

## RF-01 — Dashboard

- Mostrar ingresos y egresos del mes en curso
- Mostrar total de clientes activos
- Gráfica de ventas en dinero (filtros: 7 días, 30 días, 12 meses)
- Gráfica de productos vendidos por categoría (tazas, camisas, termos, etc.)
- Card de órdenes pendientes ordenadas por fecha de entrega más próxima
- Card de stock con highlight visual de productos con menor cantidad

## RF-02 — Kanban

- Tablero con columnas configurables: Pendiente, En curso, Terminado, Entregado
- Mover órdenes entre columnas mediante drag & drop
- Adjuntar notas internas por orden
- Al mover una orden a "Terminado", disparar automáticamente la salida de inventario correspondiente

## RF-03 — Calendario

- Visualizar fechas de entrega por orden en vista mensual/semanal
- Crear y editar notas generales por fecha o por cliente
- Almacenar archivos e imágenes de diseño vinculados a cada orden (Google Drive)
- Guardar metadatos del cliente por orden: nombre, género, destinatario del producto

## RF-04 — Inventario

- Listar productos ordenados de menor a mayor stock (prioridad de reorden)
- Registrar entradas de stock de forma manual
- Descontar stock automáticamente al completar una orden en Kanban
- Emitir alertas visuales cuando un producto cae por debajo de un umbral configurable

## RF-05 — Finanzas

- Registrar compras a proveedores como egresos
- Registrar ventas como ingresos
- Cotizador automático basado en: costo de material, mano de obra, gastos energéticos, envío y margen de ganancia deseado
- Guardar historial de cotizaciones por cliente
- Sugerir ajustes de precio basados en demanda y márgenes
- Proponer tácticas promocionales sin pérdida de rentabilidad

## RF-06 — Marketing / Redes

- Conectar cuentas de Instagram, Facebook y WhatsApp Business
- Crear y programar publicaciones desde la app
- Administrar campañas activas con fecha de inicio y fin
- Gestionar banners promocionales con control de vigencia

---

# Requerimientos no funcionales

## RNF-01 — Acceso y seguridad

- El sistema opera exclusivamente en red privada (LAN), sin exposición a internet público
- Autenticación mediante JWT con expiración configurable
- Contraseñas almacenadas con hash bcrypt (salt rounds ≥ 12)
- Un único rol de administrador en la fase inicial; arquitectura preparada para multi-rol futuro

## RNF-02 — Rendimiento

- El dashboard debe cargar sus KPIs principales en menos de 2 segundos en condiciones normales de red LAN
- Las gráficas de ventas deben soportar hasta 12 meses de datos sin degradación visible
- El inventario debe reflejar cambios de stock en tiempo real tras completar una orden (sin recarga manual)

## RNF-03 — Escalabilidad

- La arquitectura debe soportar el crecimiento de 1 a 10 usuarios concurrentes sin cambios estructurales
- PostgreSQL debe poder migrarse a un plan gestionado (Railway, Render, Supabase) sin modificar el código de aplicación
- Los módulos están desacoplados para poder extraerse como microservicios en el futuro si el negocio lo requiere

## RNF-04 — Mantenibilidad

- Screaming Architecture garantiza que cada feature sea legible e independiente
- Drizzle (mediante `drizzle-kit`) gestiona todas las migraciones de esquema de forma versionada y directa en SQL
- Variables de entorno centralizadas en `config/env.ts` (backend) y `environments/` (Angular)

## RNF-05 — Disponibilidad

- El sistema debe operar de forma continua durante el horario laboral sin interrupciones planificadas
- Los archivos de diseño almacenados en Google Drive tienen respaldo automático gestionado por Google
- La base de datos debe contar con backups periódicos automatizados (pg_dump o equivalente)

## RNF-06 — Usabilidad

- La interfaz debe ser operable por una sola persona sin formación técnica especializada
- El Kanban debe ser operable por drag & drop en dispositivos de escritorio
- El calendario y las alertas deben ser visualmente prioritarios (colores, badges) sin requerir navegación adicional

## RNF-07 — Integraciones externas

- Todas las integraciones externas (Meta, WhatsApp, Google Drive) deben fallar de forma silenciosa sin bloquear el flujo interno de la app
- Las credenciales de API de terceros deben almacenarse como variables de entorno, nunca en el código fuente

---

# Flujo de datos clave entre módulos

```
Calendario  ──→  Kanban  ──[evento: orden:terminada]──→  Inventario
                                                              │
                                                   descuenta stock
                                                              │
Inventario  ──[alerta: stock_bajo]──→  Dashboard  ←──  Finanzas
                                          ↑
                               KPIs y gráficas en tiempo real
```

---

# Decisiones técnicas registradas

| Decisión | Alternativa descartada | Razón |
| --- | --- | --- |
| PostgreSQL | SQLite | Queries analíticas complejas, concurrencia MVCC, JSONB, escalabilidad futura |
| Google Drive API | Servidor propio de archivos | Archivos de diseño son pesados; Drive elimina overhead de backup y almacenamiento |
| Event bus interno (EventEmitter) | Llamadas directas entre servicios | Mantiene los módulos desacoplados; preparado para migrar a una cola de mensajes (BullMQ, Redis) si el volumen crece |
| JWT sin sesión en servidor | Sesiones con cookie | Más simple para un solo usuario en red privada; sin estado en el servidor |

---

> Documento generado el 19 de marzo de 2026. Versión inicial — sujeto a revisión conforme avance el desarrollo.
>