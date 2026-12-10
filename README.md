# PoC y parches comprobados en laboratorio

Este repositorio contiene **parches** aplicables a proyectos originales y scripts propios organizados por CVE. Su presencia aquí no significa que un objetivo con la misma versión sea vulnerable: comprueba autenticación, configuración, arquitectura, parches del distribuidor y efecto independiente.

| Parche | Proyecto y commit base | Lo comprobado | Límite crítico |
|---|---|---|---|
| [Redis 4.0.14](patches/redis-4.0.14-rogue-server.patch) | [n0b0dyCN/redis-rogue-server](https://github.com/n0b0dyCN/redis-rogue-server), `d60f03d62a5e1e875dc72bf26ba211d7de31ad9e` | El parche aplica, pasa sintaxis y ejecutó `id` en un Redis 4.0.14 aislado. | La replicación **sustituyó el dataset** de prueba; no es una técnica segura para datos que deban preservarse. |
| [SaltStack 3000.1](patches/salt-3000.1-jasperla.patch) | [jasperla/CVE-2020-11651-poc](https://github.com/jasperla/CVE-2020-11651-poc), `eca6ba2d0845ed99c43b65295e2d42a02e6bd4f8` | El parche aplica, pasa sintaxis y un laboratorio 3000.1 confirmó ejecución de `id` como usuario `salt`; control 3000.2 no obtuvo la clave. | No se probó otro empaquetado, minion ni escalada a root. |

## Script por CVE

| Script propio | Origen de la idea | Lo comprobado | Límite crítico |
|---|---|---|---|
| [CVE-2023-0297: pyLoad](CVE-2023-0297/pyload_js2py.py) | [Exploit-DB 51532](https://www.exploit-db.com/exploits/51532); implementación nueva con codificación de formulario y cadena JavaScript | En pyload-ng `0.5.0b3.dev30`, un comando con `&` y comillas creó un marcador local exacto; `0.5.0b3.dev31` no lo creó. | Ambos POST respondieron HTTP 500. El script **no** puede confirmar ejecución desde esa respuesta; hay que verificar un efecto independiente. Ninguna identidad de proceso o máquina PG se infiere de la versión. |
| [CVE-2022-35411: rpc.py](CVE-2022-35411/rpcpy_pickle_probe.py) | [PoC de Elias Hohl](https://github.com/ehtec/rpcpy-exploit); helper propio con URL y comando explícitos | `rpc.py==0.6.0` creó marcador mediante pickle; el código del commit upstream `491e7a8` rechazó el serializador con HTTP 415 y mantuvo la llamada JSON funcional. | HTTP 200 con `TypeError` no prueba ni descarta ejecución; comprueba el marcador y la identidad del proceso en el objetivo. [Condiciones y laboratorio](CVE-2022-35411/README.md). |
| [CVE-2024-42007: php-spx](CVE-2024-42007/spx_traversal_probe.py) | [Problema y corrección upstream](https://github.com/NoiseByNorthwest/php-spx/issues/251); probe propio con clave parametrizada y control negativo | `v0.4.15` devolvió bytes de `/etc/passwd`; `v0.4.16` respondió 404. Una clave incorrecta dio 200 sin lectura. | Requiere UI habilitada, clave y acceso desde la IP; comprueba bytes, no sólo estado. [Condiciones y laboratorio](CVE-2024-42007/README.md). |
| [CVE-2024-27198: TeamCity](CVE-2024-27198/teamcity_rest_probe.py) | [Análisis de Rapid7](https://www.rapid7.com/blog/post/ra-cve-2024-27198-analysis/); implementación propia con comparación de XML y opción de crear admin | La imagen oficial `2023.05.4` dio REST directo 401 y ruta alternativa 200 con XML; `2023.11.4` dio 401 y 403. El modo opcional creó admin sintético y autenticó en la versión antigua. | El ensayo de escritura se hizo antes de crear otro administrador en la instalación inicial. El probe no prueba RCE ni CVE-2024-27199. [Condiciones y laboratorio](CVE-2024-27198/README.md). |

## Aplicación

Clona el proyecto original, cambia al commit fijado y ejecuta `git apply --check RUTA_DEL_PARCHE` antes de `git apply RUTA_DEL_PARCHE`. Revisa el diff y las dependencias del proyecto. Los SHA-256 de los parches y las recetas de laboratorio están en las fichas del manual privado. El repositorio público no contiene notas de máquinas, credenciales ni artefactos de examen.

**Verificación de este repositorio:** ambos parches se aplicaron de nuevo a sus commits base el 3 de diciembre de 2026; `python -m py_compile` y `git diff --check` pasaron. El script pyLoad se probó el 10 de diciembre de 2026 en dos entornos aislados, con escucha sólo en `127.0.0.1`. El helper rpc.py se probó el mismo día contra `0.6.0` y el código de mitigación `491e7a8`, también en loopback: hubo marcador sólo en el primero. El probe php-spx se probó el 10 de diciembre de 2026 contra `v0.4.15`, `v0.4.16` y una clave incorrecta, también en loopback. El probe TeamCity se probó el 10 de diciembre de 2026 contra `2023.05.4` y `2023.11.4` en loopback, incluida la creación opcional de admin sintético en la antigua. Esto verifica esos ensayos; la ejecución en otra instancia depende de sus condiciones.

Crédito del código base de los dos parches y de las ideas de los scripts: autores enlazados arriba. Este repositorio distribuye únicamente los cambios de compatibilidad documentados y las implementaciones propias indicadas; consulta los términos de cada proyecto original antes de redistribuir su código.
