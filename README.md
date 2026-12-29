# Ciencia y Tecnologías Cuánticas en España

*Presente, retos y oportunidades*

[Resumen ejecutivo y recomendaciones](https://ritce.hbar.es/cuantica-en-espana/) · [Primera edición completa (PDF, abril de 2025)](https://ritce.hbar.es/wp-content/uploads/2026/08/cuantica-en-espana.pdf)

El desarrollo de las tecnologías cuánticas plantea problemas científicos que
aún no sabemos resolver. Este libro blanco identifica esos retos, examina qué
capacidades tiene España para abordarlos y propone prioridades de investigación,
formación e inversión en infraestructuras. El informe analiza cómo la investigación
básica impulsa la innovación tecnológica e industrial en España.

La Red de Información y Tecnologías Cuánticas en España (RITCE) elaboró este libro
blanco en colaboración con el Grupo Especializado de Información y Tecnologías
Cuánticas de la Real Sociedad Española de Física. Su propósito es aportar la
experiencia de la comunidad investigadora a las decisiones de política científica
de España y de sus comunidades autónomas.

Los capítulos centrales abordan los retos de la comunicación, el sensado y la metrología,
la computación y la simulación cuánticas. Examinan también cómo los avances en
teoría de la información, algoritmos, materiales y fabricación hacen posibles
nuevos dispositivos y aplicaciones. Los capítulos sobre formación e
infraestructuras estudian qué necesitan los grupos de investigación y las
empresas para desarrollar tecnología propia en España.

RITCE expone sus [prioridades de política científica](https://ritce.hbar.es/politica-cientifica/)
y mantiene un [directorio de grupos de investigación](https://ritce.hbar.es/investigacion/)
que actualiza la información del anexo de la primera edición.

## Cómo contribuir

Este repositorio contiene la versión de trabajo del informe. RITCE se encarga
de su edición e invita a la comunidad a corregir errores, documentar avances y
señalar capacidades o necesidades que el informe aún no recoge.

**Aceptamos [pull requests](https://github.com/juanjosegarciaripoll/cuantica-en-espana/pulls)**
tanto para el informe como para este README. Puedes enviarlas directamente,
sin abrir antes una incidencia.

1. Abre [el texto del informe](cuantica-en-espana.tex) o [el README](README.md)
   en GitHub y pulsa el lápiz para editarlo. Si GitHub te ofrece crear una
   copia del repositorio (*fork*), acepta.
2. Guarda los cambios en una rama y abre una *pull request* dirigida a `main`.
3. Explica qué propones y por qué. Si existe una incidencia relacionada,
   enlázala para facilitar la revisión.

Si prefieres plantear una propuesta sin editar los archivos, abre una
[incidencia en GitHub](https://github.com/juanjosegarciaripoll/cuantica-en-espana/issues)
o utiliza el [formulario de contacto de RITCE](https://ritce.hbar.es/contacto/)
con el asunto «Cuántica en España».

Dedica cada propuesta a un tema. Para cambios en el informe, indica el capítulo
y el apartado. Si actualizas un dato o un resultado científico, incluye la fecha
y una referencia que permita comprobarlo. Distingue los resultados demostrados
de las aplicaciones que aún se investigan. Si aportas una figura, incluye su
procedencia y las condiciones de reutilización.

## Generar el PDF en local

Necesitas una distribución de LaTeX con pdfLaTeX, `biblatex` y el módulo de
español de `babel`. La [clase de maquetación](LegrandOrangeBook.cls) y las
[imágenes](Images/) están en el repositorio. Desde la carpeta raíz, ejecuta
tres pasadas para actualizar el índice y las referencias cruzadas.

```sh
pdflatex cuantica-en-espana.tex
pdflatex cuantica-en-espana.tex
pdflatex cuantica-en-espana.tex
```

Revisa `cuantica-en-espana.pdf` y envía solo los archivos fuente modificados.

## Licencia y atribución

© 2025 Red de Información y Tecnologías Cuánticas en España (RITCE).

El contenido original del informe se publica bajo la licencia
[Creative Commons Atribución-NoComercial-CompartirIgual 4.0 Internacional](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.es)
(CC BY-NC-SA 4.0). Puedes compartirlo y adaptarlo con fines no comerciales.
Al difundirlo, reconoce la autoría, enlaza la licencia e indica los cambios.
Si compartes una adaptación, utiliza la misma licencia o una compatible.

Al enviar una contribución, aceptas que se publique bajo esta licencia.
Los materiales de terceros conservan sus propias condiciones de uso.
La maquetación adapta [The Legrand Orange Book](https://www.latextemplates.com/template/legrand-orange-book),
de Mathias Legrand y Vel, bajo CC BY-NC-SA 4.0.

[Texto legal en español](https://creativecommons.org/licenses/by-nc-sa/4.0/legalcode.es) · [Texto íntegro en inglés](LICENSE)
