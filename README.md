# Dashboard de atención de leads · Veleta Condominio

Tablero preliminar de la Fase 2 de mejoras a SuiteCRM (Cercana). Muestra cómo atendieron los asesores los 276 leads de Veleta Condominio creados en julio y agosto de 2026.

**Versión preliminar. No es evaluación oficial de asesores.**

## Cómo verlo

- **En línea:** abre la liga de GitHub Pages del repositorio.
- **En otra computadora, sin internet:** descarga `index.html` y ábrelo con doble clic en Chrome, Edge, Firefox o Safari. No necesita instalar nada: los datos, estilos y gráficas van dentro del mismo archivo.

## Qué contiene

| Vista | Qué muestra |
| --- | --- |
| Resumen | KPIs, embudo, quién tiene los leads hoy, hallazgos y ranking |
| Embudo | Hitos directos vs acumulados y matriz de cambios de estatus |
| Primera atención | Tiempo al primer cambio de estatus y a qué estatus fue |
| Asesores | Ranking y panel de detalle por asesor |
| Distribución | Flujo de asignación, leads por semana y movimientos masivos |
| Leads | Tabla con buscador y línea de tiempo de cada lead |
| Datos y método | Verificación de datos y definiciones |

Filtros por cohorte (julio/agosto) y por asesor. Las tablas se descargan en CSV.

## Fuente de los datos

- SuiteCRM, módulo Clientes potenciales: 276 leads de Veleta Condominio creados del 1 de julio al 31 de agosto de 2026.
- Registro de cambios del CRM: 853 eventos (385 de asignación y 453 de estatus, entre otros), con corte al 20 de octubre de 2026.
- Conciliado contra el Excel del piloto V1 (`Veleta_Fase2_Dashboard_Piloto_V1_1.xlsx`).
- El tablero no incluye nombres, teléfonos ni correos de los prospectos. Los leads se identifican con los primeros 8 caracteres de su ID de SuiteCRM.

Las fechas se muestran en hora de Culiacán (UTC−7), igual que en SuiteCRM.

## Archivos

- `index.html`: el tablero completo.
- `.nojekyll`: indica a GitHub Pages que sirva el archivo tal cual.
- `README.md`: este archivo.
