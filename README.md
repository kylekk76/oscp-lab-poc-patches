# Parches de PoC comprobados en laboratorio

Este repositorio contiene **parches**, no copias de los proyectos originales. Cada parche se aplica al commit indicado. Su presencia aquí no significa que un objetivo con la misma versión sea vulnerable: comprueba autenticación, configuración, arquitectura, parches del distribuidor y efecto independiente.

| Parche | Proyecto y commit base | Lo comprobado | Límite crítico |
|---|---|---|---|
| [Redis 4.0.14](patches/redis-4.0.14-rogue-server.patch) | [n0b0dyCN/redis-rogue-server](https://github.com/n0b0dyCN/redis-rogue-server), `d60f03d62a5e1e875dc72bf26ba211d7de31ad9e` | El parche aplica, pasa sintaxis y ejecutó `id` en un Redis 4.0.14 aislado. | La replicación **sustituyó el dataset** de prueba; no es una técnica segura para datos que deban preservarse. |
| [SaltStack 3000.1](patches/salt-3000.1-jasperla.patch) | [jasperla/CVE-2020-11651-poc](https://github.com/jasperla/CVE-2020-11651-poc), `eca6ba2d0845ed99c43b65295e2d42a02e6bd4f8` | El parche aplica, pasa sintaxis y un laboratorio 3000.1 confirmó ejecución de `id` como usuario `salt`; control 3000.2 no obtuvo la clave. | No se probó otro empaquetado, minion ni escalada a root. |

## Aplicación

Clona el proyecto original, cambia al commit fijado y ejecuta `git apply --check RUTA_DEL_PARCHE` antes de `git apply RUTA_DEL_PARCHE`. Revisa el diff y las dependencias del proyecto. Los SHA-256 de los parches y las recetas de laboratorio están en las fichas del manual privado. El repositorio público no contiene notas de máquinas, credenciales ni artefactos de examen.

**Verificación de este repositorio:** ambos parches se aplicaron de nuevo a sus commits base el 3 de diciembre de 2026; `python -m py_compile` y `git diff --check` pasaron. Esto verifica el parche y su sintaxis; la ejecución completa consta en las fichas del laboratorio y depende de las condiciones descritas.

Crédito del código base: autores enlazados arriba. Este repositorio distribuye únicamente los cambios de compatibilidad documentados; consulta los términos de cada proyecto original antes de redistribuir su código.
