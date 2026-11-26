# EasyShop

Plataforma de e-commerce personalizable y de marca blanca para emprendedores. Cada emprendedor publica su propia
tienda (un despliegue = una tienda) y la administra desde un panel: diseño, catálogo, pagos, envíos, pedidos y ventas.

Proyecto desarrollado en la asignatura **Consultoría de Empresas**, con requerimientos levantados en entrevistas con
emprendedores reales.

## Equipo

* Cristóbal Quezada
* Emilio San Martín
* Giuliana Zúñiga
* Eidan Huisicán
* Luciano Araya
* Jhonatan de la Cruz
* Javier Vallejos

## Estado del proyecto

**Terminado y en producción** (noviembre de 2026).

- Se completaron 9 sprints (Sprint 0 a Sprint 8).
- Cada cliente recibió una tienda de prueba publicada en internet para usarla y comentarla.
- La plataforma está en producción en tiendas reales de emprendedores, cada una en su propio servidor.
- El despliegue definitivo en los clientes lo hace otro grupo, con el Manual de Despliegue que entregó este equipo.

Queda pendiente:

- Registrar una transferencia bancaria que llega después de que venció el plazo de pago (hoy la orden se cancela sola
  y no se puede marcar como pagada).
- Confirmar con la primera tienda real la dirección de producción del API de Chilexpress.
- Un comando que cargue datos de prueba (productos, variantes y medios de pago).

> Este repositorio es una copia para publicar el proyecto: no incluye el historial de commits ni el Manual de
> Despliegue, que contiene datos de los servidores de los clientes.

## Funcionalidades

### Tienda pública

- Landing Page configurable desde un modo de edición: carrusel de fotos y video, secciones Nosotros y Sobre mí,
  productos destacados o más vendidos, y reseñas de clientes.
- 8 temas de color (Terracota, Salvia, Pizarra, Carbón, Menta, Cielo, Lavanda y Mostaza) y 5 tipografías, todas con
  contraste WCAG 2.1 AA. Logo y favicon propios.
- Catálogo con atributos dinámicos por rubro (talla, voltaje, etc.), filtros generados a partir de ellos, colecciones,
  categorías y tres diseños: grilla de 3 columnas, grilla de 4 columnas y lista.
- Variantes (SKU) con stock propio: una variante sin stock no se puede comprar, aunque otras del mismo producto sí.
- Precio oferta con el precio original tachado, códigos de descuento (porcentaje o monto fijo) y envío gratis sobre
  un umbral.
- Blog o portafolio, reseñas con estrellas, suscripciones y cotizaciones. Todos son opcionales: el admin los activa
  desde Configuración.
- Colección privada: obras que se exhiben sin venderse, con enlace a su versión a la venta. Productos exclusivos
  para quienes tienen una suscripción vigente.
- Logo de la Universidad siempre visible, en el header o en el footer, sin opción para ocultarlo.
- Banner de consentimiento de cookies: Google Analytics y Meta Pixel solo se cargan si el visitante los acepta.

### Compra y seguimiento

- Checkout como invitado, con cuenta obligatoria o mixto, según lo que elija el admin. Inicio de sesión con Google.
- Pagos con Transbank Webpay Plus, Mercado Pago y transferencia bancaria. Solo se muestran los medios que el admin
  habilitó y configuró.
- Envíos con Chilexpress (cotización por comuna, orden de transporte y seguimiento) o retiro en el local.
- Portal de seguimiento: los compradores registrados lo ven en su historial y los invitados ingresan su número de
  orden y su correo.
- Correos automáticos en cada etapa del pedido: recepción, pago aprobado o rechazado, despacho con enlace de
  seguimiento y entrega.
- Recuperación y cambio de contraseña, y datos de facturación para compras como empresa.

### Panel de administración

- Dashboard con últimas órdenes, ventas por periodo y exportación de ventas a Excel.
- Productos con variantes, stock y galería de imágenes. Renombrar o unir categorías.
- Pedidos con estados Pendiente, Pagado, En preparación, Despachado, Entregado y Cancelado. El panel solo ofrece los
  cambios de estado permitidos.
- Medios de pago y Chilexpress configurables desde el panel. Las credenciales se guardan cifradas y nunca se muestran
  completas.
- Páginas legales editables (Términos y Condiciones, Políticas de Privacidad y de Reembolso), moderación de reseñas,
  folios de boletas y facturas, e IDs de analítica.
- Funciona en móvil, tablet y escritorio.

El [manual de uso del panel](docs/manual-uso-panel/) explica cada sección con capturas.

## Tecnologías

| Componente | Tecnología |
|---|---|
| Backend | Python 3.13, Django 6.1, Django REST Framework, SimpleJWT |
| Frontend | React 19, Vite 8, React Router |
| Base transaccional | PostgreSQL 15: usuarios, configuración, pedidos, pagos, promociones, blog y reseñas |
| Base de catálogo | MongoDB (MongoEngine): productos, atributos, variantes y stock |
| Pagos | Transbank SDK, API de Mercado Pago |
| Correo | SMTP (Gmail) o Resend con django-anymail |
| Seguridad | Argon2 para contraseñas, credenciales cifradas, HTTPS y HSTS |
| Tests | Django test runner, Vitest, Testing Library, Playwright y axe-core |
| Despliegue | Docker Compose, Gunicorn, Caddy (HTTPS automático) |

## Arquitectura

El backend sigue una **arquitectura hexagonal** (puertos y adaptadores):

- **Dominio** (`ecommerce/domain/`): reglas de negocio en Python puro, sin Django ni bases de datos.
- **Aplicación** (`ecommerce/application/`): casos de uso y puertos (interfaces) como `PaymentGateway`,
  `ShippingProvider`, `NotificationSender`, `ProductRepository` y `OrderRepository`.
- **Infraestructura** (`ecommerce/infrastructure/`): modelos de Django, repositorios de MongoDB, vistas de la API y
  adaptadores de Transbank, Mercado Pago, Chilexpress y correo.

Para sumar un proveedor de pago o de envío basta con un adaptador nuevo que implemente el puerto: el núcleo no cambia.

```text
backend_project/          # settings, urls y wsgi/asgi
ecommerce/
  domain/                 # reglas de negocio puras
  application/            # casos de uso, puertos y sus tests con fakes
  infrastructure/
    catalogo/             # documentos y repositorios de MongoDB, vistas del catálogo
    usuarios/             # usuarios, JWT y login con Google
    ventas/               # pedidos, pagos, envíos, correos y panel
frontend/
  src/                    # páginas, componentes, hooks, temas y tests de Vitest
  e2e/                    # tests de Playwright
deploy/                   # Docker Compose, Caddy y scripts para publicar una tienda
docs/                     # contratos de la API, manual del panel y evidencias de QA
```

## Cómo ejecutarlo en local

Requisitos: Python 3.12 o superior, Node.js, y Docker (para PostgreSQL y MongoDB).

```bash
# 1. Bases de datos
docker-compose up -d

# 2. Backend (copia .env.example como .env y complétalo; en desarrollo, DEBUG=True)
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser      # crea la cuenta del administrador
python manage.py runserver

# 3. Frontend (copia frontend/.env.example como frontend/.env)
cd frontend
npm install
npm run dev
```

La tienda queda en `http://localhost:5173`. Django no arranca si no puede conectarse a las dos bases de datos.

Las credenciales de pago y de Chilexpress no van en el `.env`: se cargan desde el panel (Configuración > Medios de
pago y Configuración > Envíos por courier), usando siempre los ambientes de prueba de cada proveedor.

## Tests

```bash
python manage.py test --noinput         # backend: más de 1.300 tests
cd frontend && npm run test:run         # componentes con Vitest
cd frontend && npm run test:e2e         # flujos en el navegador con Playwright (antes: npx playwright install chromium)
cd frontend && npx eslint src e2e       # lint del frontend
```

El dominio y los casos de uso se prueban con fakes de los puertos, sin bases de datos ni red. Los adaptadores se
prueban con mocks y la suite nunca llama a las APIs reales de los proveedores. GitHub Actions corre los tests del
backend con Python 3.13.

## Documentación

- [Seguridad: alcance, configuración y matriz de QA](docs/security-qa.md)
- [Contrato OpenAPI de autenticación](docs/openapi.json): registro, login JWT, renovación de tokens y Google SSO
- [Contratos del catálogo](docs/CONTRATOS_CATALOGO.md)
- [Imágenes del catálogo](docs/IMAGENES_CATALOGO.md): galerías, límites de subida e integración con React
- [Logística](docs/logistica.md)
- [Guía de pruebas de Mercado Pago](GUIA_PRUEBAS_MERCADO_PAGO.md)
- [Manual de uso del panel](docs/manual-uso-panel/)

## Metodología de trabajo

El proyecto se desarrolló con Scrum, en sprints. Cada integrante trabajó en su rama personal y sus cambios llegaron
a la rama del sprint mediante Pull Requests revisados por el equipo. Al cerrar cada sprint, la versión estable se
integró a `main`.

```text
main
└── sprint-0 … sprint-8
    ├── cristobal
    ├── emilio
    ├── giuliana
    ├── eidan
    ├── luciano
    ├── jhonatan
    └── javier
```

Flujo de cada cambio:

```text
Rama personal → commit → push → Pull Request → revisión → merge a la rama del sprint → main
```
