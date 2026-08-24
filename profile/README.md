<div align="center">

<img src="./assets/logo-draskin.png" alt="Dra Skin Derma Institute" width="320" />

# Dra Skin · Plataforma interna

**Derma Institute** · Colombia

Repositorios de software a medida para operación clínica, tesorería e integraciones.

*Acceso restringido al equipo autorizado de Dra Skin / Beautification.*

</div>

---

## Aplicaciones

| Nombre en el portal | Repositorio | Descripción |
| --- | --- | --- |
| **Portal de acceso** | [`hub`](https://github.com/Dra-Skin/hub) | Entrada única a las aplicaciones (tarjetas por módulo) |
| **Tesorería y pagos** | [`tesoreria-y-pagos`](https://github.com/Dra-Skin/tesoreria-y-pagos) | Caja, recaudo y aprobación de facturas contra Odoo |

## Datos e integración

| Área | Repositorio | Descripción |
| --- | --- | --- |
| **Mapeo de fuentes y relaciones** | [`Databases`](https://github.com/Dra-Skin/Databases) | Excel originales, diagramas DBML, diccionarios y reportes de cruces de llaves |

## Flujo de trabajo

1. Clonar el repo que corresponda.
2. Trabajar en la rama personal (`jose` u `omar`) o en una rama de feature.
3. Abrir **Pull Request** hacia `main` para revisión.

## Stack (resumen)

| Repo | Tecnología |
| --- | --- |
| `hub` | Vite + React |
| `skinbot` | Python (FastAPI), React, WhatsApp, integraciones |
| `tesoreria-y-pagos` | Python (FastAPI + uv), React, Odoo XML-RPC |
| `Databases` | Python (openpyxl), DBML, diccionarios de datos |

## Marca

Paleta institucional: `#C4AA85` · `#B4AC9A` · `#B7B4B8` · `#DAD5C7` · `#938B85`

---

<div align="center">

*Los repositorios de esta organización son privados.*

</div>
