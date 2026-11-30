# Manuscrito de la tesis de Magíster

En este repo escribo el manuscrito de mi tesis del Magíster en Ciencia de Datos. Uso la clase `umemoria` de [dccuchile/memoria-tesis-latex](https://github.com/dccuchile/memoria-tesis-latex), que ya cumple el Manual de Normalización de la FCFM, y lo tengo sincronizado con Overleaf. El código y los datos están en [tesis_magister_mds](https://github.com/TinSolis/tesis_magister_mds).

## Overleaf

Lo importé en Overleaf con New Project → Import from GitHub, usando el compilador `pdfLaTeX` y `main.tex` como documento principal.

- Si escribo en Overleaf, hago *Menu → GitHub → Push Overleaf changes to GitHub* y después `git pull` aquí.
- Si escribo en el computador, hago `git push` y después, en Overleaf, *Pull GitHub changes into Overleaf*.
- No edito en los dos lados sin sincronizar entre medio, para no generar conflictos.

## Archivos

| Archivo | Qué tiene |
|---|---|
| `main.tex` | Portada, resumen, índices, declaración de uso de IA y los `\input` de cada capítulo |
| `capitulos/cap1_introduccion.tex` | Contexto, problema, objetivos, alcances, método y estructura del documento |
| `capitulos/cap2_marco_teorico.tex` | Discurso y voto, clasificación temática, argumentos y postura, valores (Schwartz y MFT), audiovisual y emociones, evaluación de modelos y trabajos relacionados |
| `capitulos/cap3_datos.tex` | Materiales y métodos: diputados, programas, Twitter, hemiciclo, leyes y votos (con las explicaciones de voto), INA, y cómo se integran |
| `capitulos/cap4_plan_de_trabajo.tex` | Cronograma y riesgos |
| `bibliografia.bib` | Las referencias que cita el manuscrito |
| `umemoria.cls`, `umemoria-LICENSE` | La clase de la FCFM; solo le cambié que la comisión no aparezca en la portada mientras no esté definida |
| `imagenes/` | El escudo de la Universidad y el logo de la FCFM para la portada |

Este es el avance de la Entrega 3 del Seminario de Tesis I, así que solo tiene los capítulos que ya escribí. La metodología detallada, los resultados y las conclusiones los agrego cuando avance el trabajo. Los capítulos siguen la propuesta que entregué al inscribir el tema (`seminario_1/entregas/entrega_2_inscripcion_tema/propuesta_tesis.md` en el otro repo).
