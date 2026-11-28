# Cine Manager

Sistema de escritorio para la gestión de un videoclub: películas, stock, proveedores, órdenes de compra, pedidos, ventas y alquileres, con un módulo de seguridad por usuarios, grupos y permisos.

Trabajo de diploma / examen final individual de **Ingeniería de Software** (3.er año) — Bautista Marinelli Scaglia, Universidad Abierta Interamericana (UAI).

## Stack

- **C# / .NET 6** con **Windows Forms**
- **SQL Server** con **Entity Framework Core 6** (code first, migraciones)
- **iText 7** para la generación de reportes en PDF
- Gráficos con `System.Windows.Forms.DataVisualization`

## Funcionalidades

- **Gestión comercial:** películas, actores, directores, géneros, clientes, proveedores y métodos de pago.
- **Compras:** emisión y seguimiento de órdenes de compra, con estados (pendiente, parcialmente completada, completada, cerrada con faltante, cancelada) modelados con el patrón **State**.
- **Pedidos y pagos:** registro de pedidos, detalle y pagos parciales.
- **Reportes** exportables a PDF.
- **Seguridad:** inicio de sesión, cambio de clave, usuarios, grupos y acciones (permisos) organizados con el patrón **Composite**, y auditoría de sesiones y de cambios.

## Estructura

```
Cine Manager/
├── Modelo/          # Entidades, contexto de EF Core y migraciones
├── Controladora/    # Lógica de negocio (Negocio/ y Seguridad/)
└── Vista/           # Formularios de Windows Forms
Módulo de seguridad/ # Documentación: casos de uso, secuencia, clases, dominio y persistencia
Nueva Iteración/     # Diagrama de transición de estados de la orden de compra
Cine Manager.docx    # Documento del trabajo
```

La arquitectura separa **Modelo – Vista – Controladora** y la documentación sigue un enfoque UML con casos de uso especificados.

## Cómo ejecutarlo

1. Abrir `Cine Manager/Cine Manager.sln` con Visual Studio 2022 (requiere el SDK de .NET 6 y SQL Server).
2. Por defecto usa SQL Server LocalDB (`(localdb)\MSSQLLocalDB`, base `DBCineManager`); si usás otra instancia, cambiá la cadena de conexión en `Modelo/EFCore/Contexto.cs`.
3. Crear la base con las migraciones: `Update-Database` desde la consola del administrador de paquetes (proyecto `Modelo`).
4. Cargar los datos iniciales (módulos, permisos, etc.) con los scripts de `Inserts.txt`, en la raíz del repositorio.
5. Ejecutar el proyecto `Vista`.
