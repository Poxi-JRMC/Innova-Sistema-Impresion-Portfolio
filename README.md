# 📄 INOVA J.M.C. - Sistema de Impresiones

<div align="center">

![INOVA J.M.C.](https://img.shields.io/badge/INOVA%20J.M.C.-Sistema%20de%20Impresiones-blue?style=for-the-badge)
![Versión](https://img.shields.io/badge/Versión-3.0.0-green?style=for-the-badge)

**Ingeniería de Sistemas y Soluciones Tecnológicas**

*Proyecto comercial · Código no disponible públicamente*

</div>

---

## 🎯 Descripción

Sistema profesional completo para **análisis automatizado de PDFs** y **cálculo de costos de impresión** con reportes financieros ejecutivos. Desarrollado para gestión de cotizaciones, control de insumos (papel, tinta) y generación de reportes listos para impresión comercial.

El sistema permite cargar archivos PDF, detectar automáticamente color, cobertura de tinta y número de páginas, y calcular precios con márgenes configurables y redondeo comercial.

---

## ✨ Características principales

| Área | Funcionalidad |
|------|----------------|
| **Análisis de PDFs** | Detección automática de color, cobertura de tinta y número de páginas; soporte hasta 50 MB y 1000 páginas |
| **Precios** | Cálculo con redondeo a múltiplos de 0.50 Bs, factores de cobertura y márgenes editables desde la interfaz |
| **Reportes** | Generación de reportes en PDF con diseño profesional; dashboard con KPIs en tiempo real |
| **Seguridad** | Autenticación JWT, roles (admin/user), rate limiting, hashing de contraseñas |
| **Configuración** | CRUD de formatos de papel, costos de tinta y márgenes desde la interfaz, sin tocar código |
| **Integración** | Compartir cotizaciones por WhatsApp; backups y restauración de base de datos |
| **Responsive** | Uso en PC y dispositivos móviles en la misma red |

---

## 🏗️ Stack tecnológico

- **Backend:** FastAPI, SQLAlchemy, PyMuPDF (análisis PDF), ReportLab (generación PDF), JWT
- **Frontend:** React, Material-UI, Vite, Recharts, Axios
- **Base de datos:** SQLite (desarrollo) / PostgreSQL (producción)
- **Despliegue:** Docker y Docker Compose

---

## 📸 Capturas del sistema

| Login | Dashboard | Cotización |
|-------|-----------|------------|
| ![Login](screenshots/01-login.png) | ![Dashboard](screenshots/02-dashboard.png) | ![Cotización](screenshots/03-cotizacion.png) |

| Reportes | Configuración | Vista móvil |
|----------|---------------|-------------|
| ![Reportes](screenshots/04-reportes.png) | ![Configuración](screenshots/05-configuracion.png) | ![Vista móvil](screenshots/06-movil.png) |

| Extra 1 | Extra 2 | Extra 3 |
|---------|---------|---------|
| ![Extra 1](screenshots/07-extra1.png) | ![Extra 2](screenshots/08-extra2.png) | ![Extra 3](screenshots/09-extra3.png) |

*Capturas de referencia del sistema en funcionamiento.*

---

## 📁 Estructura general (resumen)

```
Sistema de Impresiones
├── Backend (API REST, análisis PDF, reportes, autenticación)
├── Frontend (interfaz web responsive, dashboard, cotizaciones)
├── Base de datos (cotizaciones, usuarios, configuración)
└── Scripts de despliegue y respaldo
```

---

## 📞 Autor y licencia

**Desarrollado por:** INOVA J.M.C.  
**Ingeniería de Sistemas y Soluciones Tecnológicas**

**Versión:** 3.0.0  

Este proyecto es **propietario**. El código fuente no está disponible públicamente.  
**© INOVA J.M.C. - Todos los derechos reservados.**

---

*Este repositorio es de carácter informativo y portfolio. Para consultas comerciales o técnicas, contactar al titular del proyecto.*
