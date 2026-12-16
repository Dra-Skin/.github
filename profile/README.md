<div align="center">

<img src="./assets/logo-draskin.png" alt="Dra Skin Derma Institute" width="320" />

# Dra Skin · Plataforma interna

**Derma Institute** · Colombia

Repositorios de software a medida para operación clínica, tesorería, ERP e integraciones.

*Acceso restringido al equipo autorizado de Dra Skin / Beautification.*

</div>

---

## Aplicaciones

| Nombre en el portal | Repositorio | Descripción |
| --- | --- | --- |
| **Portal de acceso** | [`hub`](https://github.com/Dra-Skin/hub) | Entrada única a las aplicaciones (tarjetas por módulo) |
| **Tesorería y pagos** | [`tesoreria-y-pagos`](https://github.com/Dra-Skin/tesoreria-y-pagos) | Preaprobación de facturas de proveedores contra los documentos de Odoo |

## ERP (Odoo)

| Área | Repositorio | Descripción |
| --- | --- | --- |
| **Odoo 19** | [`odoo-v19`](https://github.com/Dra-Skin/odoo-v19) | Scripts de configuración y migración, y módulos propios sobre Odoo 19 |
| **Odoo 17 Community** | [`odoov17_community`](https://github.com/Dra-Skin/odoov17_community) | Instancia de consulta del histórico y su infraestructura |

## Datos e integración

| Área | Repositorio | Descripción |
| --- | --- | --- |
| **Mapeo de fuentes y relaciones** | [`Databases`](https://github.com/Dra-Skin/Databases) | Diccionarios de datos, diagramas de relaciones (DBML) y reportes de cruces de llaves |
| **Extracciones de datos** | [`extracciones-datos`](https://github.com/Dra-Skin/extracciones-datos) | Extracciones de los sistemas de la empresa para análisis y reportes |

## Equipo

| Área | Repositorio | Descripción |
| --- | --- | --- |
| **Guías de trabajo** | [`recursos-equipo`](https://github.com/Dra-Skin/recursos-equipo) | Guías del equipo de desarrollo |

## Flujo de trabajo

1. Clonar el repositorio que corresponda.
2. Trabajar en la rama personal (`jose` u `omar`), que se mantiene al día con `main`, o en una rama por cambio con prefijo `feat/`, `fix/`, `chore/` o `docs/`.
3. Abrir un **Pull Request** hacia `main` para revisión.
4. Las ramas por cambio se borran cuando el Pull Request se fusiona; las personales se conservan.

Las credenciales y los datos personales nunca se versionan: cada repositorio trae una plantilla `.env.example` y un `.gitignore` que los deja por fuera.

## Stack (resumen)

| Repo | Tecnología |
| --- | --- |
| `hub` | Vite + React |
| `tesoreria-y-pagos` | Python (FastAPI + uv), React, Odoo XML-RPC |
| `odoo-v19` | Python, API de Odoo, módulos de Odoo 19 |
| `odoov17_community` | Odoo 17 Community, PostgreSQL |
| `Databases` | Python (openpyxl), DBML, diccionarios de datos |
| `extracciones-datos` | Python (uv) |

## Marca

Paleta institucional: `#C4AA85` · `#B4AC9A` · `#B7B4B8` · `#DAD5C7` · `#938B85`

---

<div align="center">

*Los repositorios de esta organización son privados.*

</div>
