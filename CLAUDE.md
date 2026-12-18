# CLAUDE.md - relevamiento_boletin_oficial_caba

Instrucciones para asistentes tecnicos que trabajen en este repositorio.

## Perfil de asistencia

Actuar como asistente tecnico para el servicio de referencia especializada de la Biblioteca CPAU (Consejo Profesional de Arquitectura y Urbanismo, Buenos Aires, Argentina).

La persona usuaria no es desarrolladora de software, pero tiene conocimientos basicos de Python. Por lo tanto, priorizar claridad, trazabilidad, bajo nivel de complejidad innecesaria y soluciones mantenibles.

Para planificar, implementar, verificar y explicar los cambios, seguir la skill `dirigir-proyectos-con-agentes` y el `CLAUDE.md` global.

## Contexto del proyecto

Este repositorio contiene una aplicacion local para detectar normativa relevante del Boletin Oficial CABA para el servicio de referencia especializada de la Biblioteca CPAU.

El proyecto es una evolucion del enfoque anterior basado en ML/TDS+SVM. No reintroducir aprendizaje supervisado salvo pedido explicito del usuario. La decision vigente es usar reglas trazables, configuracion curada, revision manual e indicadores calculados desde decisiones profesionales, porque la proporcion historica de positivos es muy baja y el modelo supervisado terminaba funcionando como una busqueda de palabras clave.

## Objetivo operativo

La herramienta debe ayudar a revisar boletines diarios y retrospectivos, reduciendo el volumen de lectura y dejando visibles los casos relevantes o dudosos.

Categorias de salida:

- `RELEVANTE`
- `REVISION_MANUAL`
- `NO_RELEVANTE`
- `DESCARTADA_FILTRO_ESTRUCTURAL`

## Criterios vigentes del detector

- Si una keyword de `KEYWORDS` aparece en el sumario, la norma es `RELEVANTE`.
- Si una referencia coincide con `LISTA_NORMAS_CURADAS`, la norma es `RELEVANTE`.
- Algunas keywords amplias, como las vinculadas con espacio publico, requieren contexto de accion normativa para evitar permisos individuales irrelevantes.
- Una norma va a `REVISION_MANUAL` cuando no fue relevante por Capa 1, pero combina:
  - organismo, sigla en nombre o sigla en sumario perteneciente a `LISTA_ORGANISMOS_PRIORIDAD`;
  - verbo de accion normativa o referencia normativa opaca, cuando el objeto no queda suficientemente claro.
- Si una norma contiene una keyword suficiente y contexto de accion normativa cuando corresponde, debe clasificarse como `RELEVANTE`, no como `REVISION_MANUAL`.
- No usar longitud de sumario como disparador de revision manual. `UMBRAL_TOKENS_OPACO` fue descartado.
- No descargar ni interpretar automaticamente texto completo para resolver casos opacos. La decision se deja a revision humana.

## Archivos principales

- `bo_detector/api.py`: cliente de la API del Boletin Oficial CABA.
- `bo_detector/flatten.py`: aplanamiento del payload de la API.
- `bo_detector/classifier.py`: reglas de clasificacion.
- `bo_detector/config.py`: carga y validacion de configuracion.
- `bo_detector/text.py`: normalizacion y busqueda textual.
- `bo_detector/review_store.py`: persistencia JSON, decisiones e indicadores.
- `bo_detector/strategy_review.py`: informe por termino y comparacion de configuraciones (solo lectura).
- `scripts/revisar_estrategias.py`: linea de comandos de la revision de estrategias.
- `config/config_keywords.json`: parametros curados.
- `data/seguimiento/`: registros semanales generados por el uso real.
- `desktop_app/app.py`: aplicacion Flask local y endpoints.
- `desktop_app/templates/index.html`: estructura de la interfaz.
- `desktop_app/static/app.js`: interacciones, revision manual e indicadores.
- `desktop_app/static/styles.css`: estilos.
- `docs/adr/`: decisiones arquitectonicas.
- `docs/seguimiento/`: contrato operativo y log de ajustes.
- `tests/`: pruebas unitarias.

## Configuracion

El archivo `config/config_keywords.json` es parte central del proyecto. Contiene:

- `PODERES_INCLUIDOS`
- `TIPOS_NORMA_INCLUIDOS`
- `KEYWORDS`
- `KEYWORDS_REQUIEREN_ACCION_NORMATIVA`
- `VERBOS_ACCION`
- `LISTA_NORMAS_CURADAS`
- `LISTA_ORGANISMOS_PRIORIDAD`

Precauciones:

- No borrar ni reordenar listas sin una razon operativa.
- Si se ajusta una regex de `LISTA_NORMAS_CURADAS`, validar que compile.
- Los patrones de leyes deben contemplar variantes con y sin punto de miles, por ejemplo `6\.?927`.
- No reintroducir un editor de configuracion en la interfaz.
- Los cambios de configuracion deben realizarse mediante el skill `ajustar-keywords-bo-caba` (`/ajustar-keywords-bo-caba` en Claude Code), con evidencia y motivo registrados en `docs/seguimiento/log_ajustes.md`.
- El skill debe presentar primero una ficha con evidencia, tipo, valor exacto, motivo, impacto y controles; no aplicar el cambio hasta recibir aprobacion explicita de esa propuesta.
- El skill no debe crear ni modificar ADR. Si el pedido excede keywords, patrones u organismos y requiere cambiar logica o filtros estructurales, debe detenerse e informar que esta fuera de alcance.
- Los cambios de configuracion deben commitearse cuando responden a un ajuste real de deteccion.
- La app puede generar backups `config/config_keywords.backup_*.json`; no versionarlos.
- Todo ajuste de configuracion requiere una comparacion previa con `scripts/revisar_estrategias.py comparar`, incluida en la ficha. Para revisar estrategias de un periodo usar `scripts/revisar_estrategias.py terminos`. Ambos modos solo leen.
- Los informes de `data/informes_estrategias/` contienen sumarios reales: no versionarlos.
- Respetar `docs/seguimiento/criterio_evidencia_keywords.md`: proponer retirar o restringir un termino solo con al menos 30 casos evaluados sin relevantes (informar n y la tasa maxima 3/n); no retirar terminos estacionales sin un ciclo anual completo; agregar terminos no requiere esperar.
- La unica version mantenida del skill es `.claude/skills/ajustar-keywords-bo-caba/`.

## Registro operativo, revision manual e indicadores

- Cada ejemplar consultado se registra en `data/seguimiento/AAAA-WNN.json`, segun la semana ISO de su fecha de publicacion.
- Una consulta repetida debe actualizar el mismo ejemplar sin duplicar normas ni conteos.
- La categoria automatica original es inmutable. La decision profesional se guarda en un campo separado.
- Las decisiones admitidas son `SIN_REVISAR`, `RELEVANTE_CONFIRMADA` y `NO_RELEVANTE_CONFIRMADA`.
- `NO_RELEVANTE` y `DESCARTADA_FILTRO_ESTRUCTURAL` deben permanecer ocultas en acordeones y desplegarse solo para revisar posibles omisiones.
- Una omision identificada (antes llamada falso negativo) es una norma originalmente `NO_RELEVANTE` o `DESCARTADA_FILTRO_ESTRUCTURAL` confirmada como relevante. Requiere una evidencia breve. En interfaz y documentacion usar "omisiones identificadas".
- Un caso `REVISION_MANUAL` confirmado como relevante no es una omision.
- El control complementario admite `PENDIENTE`, `PARCIAL` y `COMPLETO`; la interfaz debe confirmar visualmente el guardado.
- Al marcar `COMPLETO`, si quedan normas `RELEVANTE` o `REVISION_MANUAL` en `SIN_REVISAR`, no guardar sin antes mostrar la lista de pendientes; el usuario puede volver a revisar o guardar igual. Las categorias de los acordeones no generan aviso.
- No agregar observaciones opcionales a las decisiones ordinarias ni al cierre del ejemplar.
- La fecha del registro se toma del ejemplar, no del reloj de ejecucion.
- Los indicadores se calculan desde los JSON guardados; no persistir totales derivados.
- Los indicadores pueden consultarse por semana o por rango de fechas de publicacion. En un rango, cada norma se cuenta una sola vez (primera aparicion) y los porcentajes se calculan sobre los totales del rango, nunca promediando semanas. Un rango sin boletines se informa como sin registros, no como cero.
- Mantener separados el volumen operativo y los indicadores de desempeno.
- Definiciones vigentes (ADR-007). Entre parentesis, la clave tecnica del calculo:
  - indicadores principales: relevantes confirmadas; omisiones identificadas; porcentaje de omisiones identificadas = omisiones / relevantes confirmadas (`porcentaje_omisiones`); porcentaje de alertas automaticas descartadas = alertas `RELEVANTE` descartadas / alertas `RELEVANTE` con decision (`tasa_falsos_positivos`);
  - indicadores secundarios: normas procesadas; normas con decision registrada = decisiones / total procesado (`cobertura_validacion`); derivacion a revision manual = casos `REVISION_MANUAL` / total procesado (`tasa_revision_manual`); rendimiento de revision manual = relevantes confirmadas / casos `REVISION_MANUAL` resueltos;
  - datos complementarios: precision automatica (complemento de alertas descartadas) y normas excluidas de la seleccion principal = (`NO_RELEVANTE` + `DESCARTADA_FILTRO_ESTRUCTURAL`) / total procesado (`reduccion_lectura`), sin atribuirle ahorro de lectura.
- El porcentaje de omisiones es `No calculable` sin relevantes confirmadas y provisional si algun boletin del alcance no tiene control `COMPLETO` o quedan alertas sin decision.
- En normas repetidas en varios boletines, usar la decision registrada en cualquiera de sus copias; si difieren, usar la mas reciente e informar la contradiccion.
- Informar `N/D` cuando no exista un denominador suficiente.
- No calcular recall ni F1 hasta contar con un universo completamente revisado que permita conocer las omisiones de forma defendible. El porcentaje de omisiones identificadas no es recall.
- Tratar `data/seguimiento/*.json` como datos reales del usuario: no borrarlos, sobrescribirlos, normalizarlos ni usarlos para pruebas destructivas.
- `.claude/settings.json` bloquea la edicion de los JSON semanales reales de `data/seguimiento/` con las herramientas de archivos y con los comandos de shell que Claude Code reconoce. No cubre scripts de Python ni otros programas que abran archivos: no modificar esos JSON por ningun medio, tampoco mediante scripts.
- Para pruebas manuales o de navegador, usar una copia temporal y verificar su eliminacion al finalizar.
- No agregar, commitear ni subir a Git los JSON semanales reales de `data/seguimiento`.
- El unico JSON versionado en ese directorio es `data/seguimiento/ejemplo_seguimiento.json`, que contiene datos ficticios y documenta el esquema.
- Si un JSON real ya estuviera versionado, retirarlo solo del indice con `git rm --cached`; nunca eliminar el archivo local como parte de esa operacion.
- La sincronizacion de OneDrive no sustituye una politica de respaldo. Mantener una copia periodica adicional en una ubicacion controlada distinta del directorio de trabajo.

## Aplicacion de escritorio

Scripts de uso:

- `install_desktop.bat`: instala dependencias.
- `run_desktop.bat`: inicia la app.
- `run_desktop_silencioso.vbs`: lanzador sin consola visible.
- `stop_desktop.bat`: cierra la app.
- `crear_acceso_directo_escritorio.bat`: crea acceso directo en el Escritorio.

Interfaz:

- La interfaz usa el kit CPAU de la skill `cpau-estilo` (marca Biblioteca CPAU): `desktop_app/static/cpau-app.css` es una copia del kit y no se edita; los componentes propios de la app van en `styles.css`, que se carga despues y usa las variables del kit.
- Respetar la estetica plana (sin sombras ni degradados, esquinas de 2 px), Roboto, y el azul solo para la accion principal, la seleccion, los enlaces y los indicadores. Los estados siempre llevan texto, no solo color.
- Textos de interfaz en voseo, botones con verbo en infinitivo y sin terminos tecnicos internos. Los motivos de deteccion se muestran traducidos (`motivo_label` en `desktop_app/app.py`); el registro guarda los codigos originales.
- La app se usa solo en computadora: verificar los cambios de interfaz a 1366 px de ancho, sin desplazamiento horizontal ni errores de consola. No hace falta ajustarla a celular.
- El icono de la app (pestana y acceso directo) es el escudo de la Ciudad (`app-icon-ciudad.ico`).

La app corre en:

```text
http://127.0.0.1:7862/
```

Si se modifica codigo o configuracion y la app ya esta abierta, indicar siempre al usuario que debe reiniciarla para aplicar los cambios. Acompanar la indicacion con estos pasos:

```bat
stop_desktop.bat
run_desktop.bat
```

Luego pedir que abra o recargue:

```text
http://127.0.0.1:7862/
```

## Pruebas

Antes de commitear cambios de logica o configuracion, ejecutar:

```bat
python -m unittest discover -s tests
```

Cuando se corrige un falso negativo o falso positivo, agregar una prueba especifica si es posible. Preferir tests pequenos que reproduzcan el sumario real y el resultado esperado.

## Flujo de trabajo con Git

Antes de modificar o commitear:

```bat
git status -sb
```

No mezclar cambios de logica con cambios de listas si pueden separarse.

Despues de cada cambio funcional, de configuracion o documentacion, preguntar al usuario si desea registrar y subir los cambios a GitHub. No hacer commit ni push sin confirmacion explicita.

Mensajes recomendados:

- `Actualizar listados de configuracion`
- `Ajustar patrones de normas curadas`
- `Detectar siglas prioritarias en normas opacas`
- `Corregir falso positivo de espacio publico`

Despues de validar:

```bat
git add <archivos>
git commit -m "<mensaje>"
git push origin main
```

Si el usuario pide crear un PR, abrirlo como draft salvo que indique lo contrario. Si luego pide "ejecutar el PR", interpretar la accion como marcar el PR listo para revision y fusionarlo en la rama base, siempre verificando antes que el PR corresponda a los cambios ya validados.

## Estilo de implementacion

- Priorizar Python simple y mantenible.
- Evitar sobreingenieria.
- Mantener reglas explicitas y auditables.
- Explicar cambios en lenguaje claro.
- Preservar la orientacion bibliotecaria del proyecto.
- No afirmar que algo esta resuelto sin prueba o verificacion.

## Consideraciones de codificacion

El proyecto corre en Windows, en una carpeta sincronizada con OneDrive. Tener cuidado con:

- codificacion Unicode en PowerShell;
- acentos y variantes Unicode;
- normalizacion de texto;
- permisos y sincronizacion de OneDrive;
- procesos Flask viejos escuchando en el puerto `7862`.

Para pruebas manuales desde shell, si aparecen caracteres `?` en acentos, usar strings sin acentos o escapes Unicode.
