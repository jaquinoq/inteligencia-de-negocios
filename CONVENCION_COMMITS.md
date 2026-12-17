# Convención de Commits – Proyecto SSIS (.dtsx) en Visual Studio

Este documento establece las convenciones de nombres de commits para mantener un historial de cambios claro, limpio y comprensible, especialmente al trabajar con paquetes de SSIS (.dtsx) que pueden 
generar cambios irrelevantes para la lógica del proyecto.

---

## Objetivo

- Clasificar correctamente los commits entre **cambios funcionales y no funcionales**.
- Evitar confusiones al revisar el historial de cambios en Git.
- Mantener trazabilidad sin ruido innecesario.

---

## Convenciones por tipo de cambio

### Cambios **no funcionales** (Visuales, técnicos, automáticos)

| Tipo          | Descripción                                                | Ejemplo |
|---------------|------------------------------------------------------------|---------|
| `chore(ui)`   | Cambios visuales: posición de tareas o contenedores       | `chore(ui): reubicación de componentes en flujo de ventas.dtsx` |
| `chore(vars)` | Ajustes menores de variables (nombre, orden)              | `chore(vars): renombrada variable interna en ETLClientes.dtsx` |
| `chore(meta)` | Cambios automáticos del entorno (metadatos, tiempos, etc.)| `chore(meta): actualización automática de ejecución en paquete` |
| `chore(guid)` | Cambios de IDs/GUIDs regenerados por Visual Studio        | `chore(guid): nuevos GUIDs por cambio en propiedades visuales` |

---

### Cambios **funcionales** (lógica de datos, procesos, validaciones)

| Tipo        | Descripción                                                  | Ejemplo |
|-------------|--------------------------------------------------------------|---------|
| `feat`      | Nueva funcionalidad agregada                                 | `feat: agregado paso de validación para carga de clientes` |
| `fix`       | Corrección de errores funcionales                            | `fix: solución al mapeo incorrecto de columnas` |
| `refactor`  | Reorganización interna sin alterar funcionalidad             | `refactor: separación de flujo en tareas independientes` |
| `perf`      | Mejora de rendimiento del flujo                              | `perf: reducción de carga en buffer mediante transformación directa` |

---

## Reglas para escribir commits

- Usa **tiempo presente**, por ejemplo: `agrega`, `corrige`, `ajusta`.
- Mantén el mensaje **breve pero específico**.
- En cambios no funcionales, puedes añadir:  
  `(sin impacto funcional)`  
  Ejemplo:
	chore(ui): cambio en diseño de CargaDiaria.dtsx (sin impacto funcional)