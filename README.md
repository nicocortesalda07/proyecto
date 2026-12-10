# 🔧 Ferretería Cuéllar — Software Inteligente de Inventarios

> **"Control inteligente para un inventario eficiente."**

Sistema de información para la **gestión de inventarios, ventas y compras** de la Ferretería Cuéllar. Reemplaza los registros manuales y las hojas de Excel por una solución centralizada que controla existencias en tiempo real, genera alertas de stock bajo y produce reportes para la toma de decisiones.

Proyecto desarrollado como parte del programa **Tecnólogo en Análisis y Desarrollo de Software (ADSO)** del **SENA** — Centro Multisectorial y del Desarrollo Campesino, Girardot.

![Estado](https://img.shields.io/badge/estado-en%20desarrollo-orange)
![SENA](https://img.shields.io/badge/SENA-ADSO-blue)
![Ficha](https://img.shields.io/badge/ficha-3489277-lightgrey)

---

## 📑 Tabla de contenido

- [Problema que resuelve](#-problema-que-resuelve)
- [Objetivos](#-objetivos)
- [Módulos del sistema](#-módulos-del-sistema)
- [Roles de usuario](#-roles-de-usuario)
- [Requerimientos](#-requerimientos)
- [Base de datos](#-base-de-datos)
- [Flujos principales](#-flujos-principales)
- [Indicadores de gestión (KPI)](#-indicadores-de-gestión-kpi)
- [Tecnologías](#-tecnologías)
- [Instalación](#-instalación)
- [Estructura del repositorio](#-estructura-del-repositorio)
- [Documentación](#-documentación)
- [Autor](#-autor)

---

## ❗ Problema que resuelve

El control manual o con hojas de cálculo genera:

- Diferencias entre el inventario físico y el registrado.
- Dificultad para encontrar productos.
- Ventas de artículos que realmente no están disponibles.
- Compras tardías por falta de alertas.
- Acumulación de productos con baja rotación.
- Pérdidas por daños, vencimientos o errores.
- Falta de información sobre los productos más vendidos, ganancias y costos reales.

## 🎯 Objetivos

**General:** desarrollar e implementar un software inteligente que permita administrar de forma eficiente el control de productos, optimizar almacenamiento, compras y ventas, y mejorar la toma de decisiones con información actualizada y confiable.

**Específicos:**

1. Diseñar e implementar una base de datos segura y confiable para productos, proveedores y movimientos de inventario.
2. Desarrollar un módulo para registrar con precisión entradas, salidas y actualizaciones de productos.
3. Monitorear las existencias en tiempo real y generar alertas por stock bajo o necesidad de reposición.
4. Generar reportes automáticos sobre inventario, ventas y movimientos.

## 🧩 Módulos del sistema

| Módulo | Funciones |
|---|---|
| **Usuarios y roles** | Inicio de sesión, roles, permisos y recuperación de contraseña. |
| **Productos** | Crear, editar, consultar y desactivar productos. |
| **Categorías** | Organizar artículos por tipo, marca o familia. |
| **Inventario** | Control de existencias, ubicaciones, mínimos y máximos. |
| **Compras** | Proveedores, órdenes de compra y recepción de mercancía. |
| **Ventas** | Registro de salidas, actualización de stock y comprobantes. |
| **Devoluciones** | Devoluciones de clientes y a proveedores. |
| **Reportes** | Ventas, movimientos, existencias y productos críticos. |
| **Alertas** | Bajo stock, productos sin movimiento o inconsistencias. |
| **Inteligencia** | Recomendación de reposiciones y análisis de la demanda. |
| **Auditoría** | Registro de quién hizo cada cambio y cuándo. |

## 👥 Roles de usuario

- **Administrador** — gestiona usuarios, proveedores, órdenes de compra y auditoría.
- **Cajero** — registra ventas, cotizaciones, devoluciones y clientes.
- **Bodeguero / Encargado de bodega** — registra y actualiza productos, recibe alertas de reabastecimiento.

## 📋 Requerimientos

El proyecto define **40 requerimientos** (funcionales y no funcionales) y **27 historias de usuario**. Algunos de los más importantes:

| ID | Requerimiento | Prioridad |
|---|---|---|
| REQ-01 | Login de usuarios | Alta |
| REQ-02 | Gestión de inventario (registrar, actualizar, eliminar productos) | Alta |
| REQ-03 | Control de ventas con descuento automático de stock | Alta |
| REQ-04 | Alertas de stock bajo | Media |
| REQ-07 | Reportes de ventas diarios, semanales y mensuales | Alta |
| REQ-09 | Cifrado de contraseñas y protección de datos | Alta |
| REQ-13 | Roles y permisos | Alta |
| REQ-16 | Lectura de código de barras | Alta |
| REQ-17 | Cierre de caja | Alta |
| REQ-32 | Gestión de compras a proveedores | Alta |
| REQ-33 | Venta por unidad, metro, kilo o galón | Alta |

> El listado completo está en el documento del proyecto (ver [Documentación](#-documentación)).

## 🗄️ Base de datos

Base de datos relacional con las siguientes entidades principales: `usuarios`, `clientes`, `categorias`, `productos`, `proveedores`, `ventas`, `detalle_venta`, `pedidos` y `detalle_pedido`.

> ⚠️ Diagrama representativo; ajusta nombres de campos y relaciones al script SQL final.

```mermaid
erDiagram
    USUARIOS ||--o{ VENTAS : registra
    USUARIOS ||--o{ PEDIDOS : registra
    CLIENTES ||--o{ VENTAS : realiza
    CATEGORIAS ||--o{ PRODUCTOS : clasifica
    PROVEEDORES ||--o{ PEDIDOS : recibe
    VENTAS ||--|{ DETALLE_VENTA : contiene
    PEDIDOS ||--|{ DETALLE_PEDIDO : contiene
    PRODUCTOS ||--o{ DETALLE_VENTA : se_vende_en
    PRODUCTOS ||--o{ DETALLE_PEDIDO : se_pide_en

    USUARIOS {
        int id_usuario PK
        varchar nombre
        varchar correo UK
        varchar contrasena
        enum rol
        boolean estado
        timestamp creado_en
    }
    CLIENTES {
        int id_cliente PK
        varchar nombre
        enum tipo_documento
        varchar documento UK
        varchar telefono
        varchar correo
        text direccion
        timestamp creado_en
    }
    CATEGORIAS {
        int id_categoria PK
        varchar nombre
        text descripcion
    }
    PRODUCTOS {
        int id_producto PK
        varchar codigo UK
        varchar nombre
        text descripcion
        int categoria FK
        decimal precio_compra
        decimal precio_venta
        int stock_actual
        int stock_minimo
    }
    PROVEEDORES {
        int id_proveedor PK
        varchar nombre_empresa
        varchar telefono
        varchar correo
        text direccion
        timestamp creado_en
    }
    VENTAS {
        int id_venta PK
        int cliente_id FK
        int usuario_id FK
        timestamp fecha_venta
        enum metodo_pago
        decimal total
    }
    DETALLE_VENTA {
        int id_detalle PK
        int venta_id FK
        int producto_id FK
        int cantidad
        decimal precio_unitario
        decimal subtotal
    }
    PEDIDOS {
        int id_pedido PK
        int proveedor_id FK
        int usuario_id FK
        timestamp fecha_pedido
        date fecha_estimada
        enum estado
        decimal total
    }
    DETALLE_PEDIDO {
        int id_detalle PK
        int pedido_id FK
        int producto_id FK
        int cantidad
        decimal precio_unitario
    }
```

## 🔄 Flujos principales

**Venta (salida de inventario)**

1. Iniciar venta → 2. Buscar producto (por código o nombre) → 3. Consultar stock →
4. Si hay unidades, se agrega a la venta; si no, se informa que no hay existencias →
5. Confirmar venta → 6. Descontar inventario → 7. Generar comprobante.

**Acceso al sistema**

Inicio de sesión → validación de usuario y contraseña → menú principal → gestión de inventario (entradas / salidas) → actualización de inventario → reportes → cierre de sesión.

**Otros flujos documentados:** devolución de productos, registro de proveedores, registro de productos y reportes de inventario.

## 📊 Indicadores de gestión (KPI)

| Indicador | Fórmula |
|---|---|
| Rotación de inventario | Costo de mercancía vendida ÷ Inventario promedio |
| Exactitud de inventario | (Conteo físico ÷ Conteo en sistema) × 100 |
| Tiempo promedio de atención | Suma de tiempos ÷ Clientes atendidos |
| Pedidos entregados a tiempo | (Pedidos a tiempo ÷ Total de pedidos) × 100 |
| Satisfacción del cliente | (Clientes satisfechos ÷ Encuestados) × 100 |
| Productos vencidos o dañados | (Unidades vencidas o dañadas ÷ Total en inventario) × 100 |

## 🛠️ Tecnologías

> Completa esta sección con las tecnologías que realmente uses en el proyecto.

| Capa | Tecnología |
|---|---|
| Frontend | _por definir_ |
| Backend | _por definir_ |
| Base de datos | _por definir (MySQL / MariaDB)_ |
| Control de versiones | Git y GitHub |

## 🚀 Instalación

> Ajusta los comandos según el stack que elijas.

```bash
# 1. Clonar el repositorio
git clone https://github.com/<tu-usuario>/<tu-repositorio>.git
cd <tu-repositorio>

# 2. Instalar dependencias
# (ejemplo: npm install / pip install -r requirements.txt)

# 3. Crear la base de datos e importar el script
# mysql -u <usuario> -p < database/schema.sql

# 4. Configurar variables de entorno
cp .env.example .env

# 5. Ejecutar el proyecto
# (ejemplo: npm run dev)
```

## 📁 Estructura del repositorio

> Estructura sugerida; modifícala según tu proyecto.

```
.
├── database/        # Scripts SQL (esquema y datos de prueba)
├── docs/            # Documento del proyecto, diagramas y manuales
├── src/             # Código fuente
├── .env.example
└── README.md
```

## 📚 Documentación

El documento completo del proyecto incluye: planteamiento del problema, justificación, marcos de referencia, estudio administrativo (misión, visión, políticas y valores), requerimientos, historias de usuario, diagramas, indicadores (KPI), manuales y alineación con la **norma ISO 9001:2015**.

## 🎨 Identidad corporativa

- **Colores:** Azul (confianza y tecnología) · Naranja (energía y dinamismo) · Blanco (organización y claridad).

## 👤 Autor

**Nicolás Cortés Aldana**
Aprendiz — Tecnólogo en Análisis y Desarrollo de Software (ADSO), SENA
Ficha: 3489277 · Centro Multisectorial y del Desarrollo Campesino, Girardot

**Instructor:** Juan Manuel García García

---

© 2026 Ferretería Cuéllar — Proyecto académico SENA.
