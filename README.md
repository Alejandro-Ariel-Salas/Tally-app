# Tally 

**Tally** es una aplicación web *mobile-first* diseñada para ayudar a microemprendedores (especialmente del rubro indumentaria y ventas por redes sociales) a reemplazar el cuaderno de papel por una herramienta rápida, intuitiva y accesible desde el celular.

---

## El Problema
Quienes inician un emprendimiento vendiendo por WhatsApp o Instagram suelen llevar el registro en cuadernos o notas del teléfono, lo que genera tres problemas críticos:
1. **Descontrol de variantes:** No alcanza con saber cuántas prendas hay, sino qué **talle y color** específico queda disponible.
2. **Pérdida de rastro en pagos parciales ("fiados"):** Dificultad para calcular cuánto entregó cada cliente y cuánto saldo resta cobrar.
3. **Confusión entre ingresos y ganancia real:** Falta de visibilidad sobre el margen neto frente al costo de reposición de mercadería.

## Funcionalidades Principales (MVP)
* **Venta en 3 toques:** Selección rápida de producto/variante con descuento automático de stock.
* **Gestión de Stock por Variantes:** Control granular por talle, color, precio de costo y precio de venta, con generación de lista rápida para compartir por WhatsApp.
* **Cuenta Corriente y Pagos Parciales:** Registro de señas, entregas en cuotas informales y cálculo automático de saldos pendientes por cliente.
* **Tablero de Resumen:** Visualización clara del total vendido, ganancia neta estimada y capital pendiente de cobro.
* **Arquitectura Multi-Tenant:** Aislamiento de datos por tienda (`TiendaId`), permitiendo escalar el sistema a múltiples emprendedores de forma segura.

---

## Stack Tecnológico

### Backend (`/backend`)
* **.NET 8 / ASP.NET Core Web API**
* **Clean Architecture** en 4 capas (`Domain`, `Application`, `Infrastructure`, `API`) + Tests Unitarios (`xUnit`).
* **Patrón CQRS ligero:** Separación estricta de casos de uso en *Commands*, *Queries* y *DTOs*.
* **Entity Framework Core** con soporte para migraciones y carga inicial de datos (*Seeds*).
* **Autenticación JWT** con aislamiento de contexto por tienda.

### Frontend (`/frontend`)
* **React + TypeScript** (construido con **Vite**).
* **Tailwind CSS** con diseño *Mobile-First* pensado para uso ágil desde smartphones.

---

## 📂 Estructura del Proyecto

```text
tally-app/
├── backend/
│   ├── src/
│   │   ├── Tally.Domain/          # Entidades puras, reglas de negocio e interfaces
│   │   ├── Tally.Application/     # Casos de uso (Commands/Queries), DTOs y validaciones
│   │   ├── Tally.Infrastructure/  # DbContext, repositorios, migraciones y servicios externos
│   │   └── Tally.API/             # Controladores REST, middlewares y configuración DI
│   └── tests/
│       └── Tally.UnitTests/       # Pruebas unitarias de lógica de negocio
│
└── frontend/
    └── src/
        ├── api/                   # Cliente HTTP e interceptores de autenticación
        ├── components/            # Componentes de UI reutilizables
        ├── context/               # Estado global de sesión y tienda
        ├── pages/                 # Vistas principales (Inicio, Nueva Venta, Stock, Clientes)
        └── types/                 # Contratos TypeScript alineados con los DTOs de la API
