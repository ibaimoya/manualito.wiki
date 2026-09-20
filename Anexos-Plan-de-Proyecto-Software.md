# Plan de Proyecto Software

## Introducción

La fase de planificación es una de las más críticas de cualquier proyecto *software*. En ella se estima el trabajo, el tiempo y el coste que puede suponer su realización, para lo cual es necesario analizar con detalle cada una de las partes que lo componen. Además de permitir estimar los recursos necesarios, este análisis facilita y agiliza la toma de decisiones en las etapas futuras del desarrollo.

Normalmente, la planificación de un proyecto se separa en dos partes:



- A la parte que organiza el trabajo a lo largo del tiempo se le denomina **planificación temporal**.
- A la parte que evalúa si el proyecto es realista y factible se le denomina **estudio de viabilidad**.



En la planificación temporal se elabora un programa de tiempos en el que se estima la duración de cada tarea del proyecto. Además, se fijan una **fecha de inicio**, una **fecha de finalización estimada**, que se suele fijar algo antes de la fecha límite para congelar el desarrollo de nuevas funcionalidades y poner como objetivo probar el producto y detectar errores y, por último, la **fecha límite**, que coincide con la fecha pactada con el cliente para entregar el producto finalizado de acuerdo con los requisitos indicados por este.

A la hora de estimar tiempos es importante no solo basarse en experiencias previas con tareas similares, sino también tener en cuenta que ciertas tareas pueden estar en una situación de bloqueo hasta que otras terminen.

Por otra parte, el estudio de viabilidad determina si completar el proyecto, tanto a nivel legal, como dentro de los plazos establecidos con ciertos límites económicos es algo realista, por lo tanto, se divide en dos apartados:



- La parte que estima los costes que conlleva desarrollar el proyecto y sus posibles beneficios se conoce como **viabilidad económica**.
- La parte que analiza los apartados legales que pudiesen reportar conflictos, como por ejemplo las licencias de las diferentes herramientas que se van a usar, se conoce como **viabilidad legal**.



## Planificación temporal

La entrega está prevista para el 17 de septiembre de 2026. El registro de trabajo comienza el 26 de febrero de 2026, por lo que la estimación económica toma como referencia los 204 días naturales comprendidos entre ambas fechas, incluidas las dos. Las fechas y horas de los *Sprints* recogen el seguimiento realizado, mientras que la fecha de entrega fija el límite previsto para completar el desarrollo y la documentación.

Para la planificación temporal se ha seguido una **metodología ágil** adaptada a las características y necesidades del proyecto. El desarrollo se ha dividido en iteraciones, denominadas *Sprints*. Cada una de ellas se estructuraba en torno a una reunión de equipo en la que se exponían **los puntos tratados** durante dicha iteración, **los problemas** que habían surgido a raíz del desarrollo de las tareas y, por último, **los objetivos previstos** de cara al cierre de la siguiente iteración.

La duración de cada *Sprint* ha sido de **2 semanas**, salvo en algunas iteraciones concretas, en las que surgieron imprevistos.

Para organizar las tareas propuestas en cada *Sprint* se ha usado un ***tablero Kanban*** en el que se iba marcando cuando se estaba trabajando en una tarea o cuando se podía dar por finalizada.

En los siguientes apartados se detalla cada uno de los *Sprints* por separado.

### *Sprint* 0: Planteamiento inicial e investigación

**Duración:** del 26 de febrero al 12 de marzo de 2026. Este *Sprint* dio comienzo oficialmente al proyecto, aunque es cierto que se realizó un estudio de viabilidad mínimo previo a este proyecto. En la reunión inicial se explicó la idea más a fondo y se debatió qué dirección se quería que tomase el proyecto desde el principio. Por tanto, este *Sprint* se centró en investigar y recopilar información útil para asentar una buena base y en empezar a montar el principio del *pipeline*, comenzando por el **reconocimiento óptico de caracteres** (OCR, del inglés *Optical Character Recognition*).

El desglose en tareas junto con los campos asociados a cada una se recoge en la figura [A.1](#fig-sprints-sprint0).

<a name="fig-sprints-sprint0"></a>

![Tablero del Sprint 0.](https://raw.githubusercontent.com/wiki/ibaimoya/manualito/images/anexos/plan-de-proyecto-software/sprint-00.png)

Figura A.1: Tablero del *Sprint* 0.

Se emplearon 13 horas y media de las 17 estimadas, y se completaron todas las tareas previstas.

### *Sprint* 1: Arquitectura base, CI y módulo OCR

**Duración:** del 12 de marzo al 26 de marzo de 2026. Con una idea más asentada acerca de la dirección del proyecto, este *Sprint* se centró en configurar el repositorio y su **integración continua** (CI, del inglés *Continuous Integration*). Además, se creó una base de arquitectura sobre la que empezar a desarrollar las funcionalidades. Por otro lado, se investigaron y probaron diferentes opciones de OCR, de **generación aumentada por recuperación** (RAG, del inglés *Retrieval-Augmented Generation*) y de **grandes modelos de lenguaje** (LLM, del inglés *Large Language Model*).

El desglose en tareas junto con los campos asociados a cada una se recoge en la figura [A.2](#fig-sprints-sprint1).

<a name="fig-sprints-sprint1"></a>

![Tablero del Sprint 1.](https://raw.githubusercontent.com/wiki/ibaimoya/manualito/images/anexos/plan-de-proyecto-software/sprint-01.png)

Figura A.2: Tablero del *Sprint* 1.

Se emplearon 24 horas de las 24 estimadas, y se completaron todas las tareas previstas.

### *Sprint* 2: Migración a microservicios, RAG y LLM

**Duración:** del 26 de marzo al 16 de abril de 2026. Este *Sprint* se centró en pulir la estructura base del proyecto y migrar la arquitectura monolítica a una arquitectura de microservicios, en la que se planteó mover cada elemento lo suficientemente grande, como por ejemplo, el LLM o el OCR, a su propio módulo en el que poder modificarse o instalar dependencias sin afectar al resto del sistema [[1](https://martinfowler.com/articles/microservices.html)]. Adicionalmente, se hizo uso de esta nueva arquitectura para montar la primera versión del *pipeline*, conectando el RAG con el LLM.

El desglose en tareas junto con los campos asociados a cada una se recoge en la figura [A.3](#fig-sprints-sprint2).

<a name="fig-sprints-sprint2"></a>

![Tablero del Sprint 2.](https://raw.githubusercontent.com/wiki/ibaimoya/manualito/images/anexos/plan-de-proyecto-software/sprint-02.png)

Figura A.3: Tablero del *Sprint* 2.

Se emplearon 28 horas frente a las 20 estimadas, y se completaron todas las tareas previstas.

### *Sprint* 3: Estabilización y optimización del motor de IA

**Duración:** del 16 de abril al 23 de abril de 2026.

Este *Sprint* se centró en mejorar la estabilidad y optimizar el motor de Inteligencia artificial (IA) de la aplicación, formado por el RAG y el LLM. Para ello, se establecieron una serie de requisitos y se siguió un enfoque de desarrollo guiado por pruebas (TDD, del inglés *Test-Driven Development*) [[2](https://agilealliance.org/glossary/tdd/)], con el objetivo de validar el comportamiento esperado de dichos módulos.

Por otro lado, se hizo un análisis del estado del arte de **modelos de síntesis de voz** (TTS, del inglés *Text-To-Speech*) y un estudio de viabilidad mínimo, sobre todo de cara a las limitaciones a nivel de *hardware* disponible.

El desglose en tareas junto con los campos asociados a cada una se recoge en la figura [A.4](#fig-sprints-sprint3).

<a name="fig-sprints-sprint3"></a>

![Tablero del Sprint 3.](https://raw.githubusercontent.com/wiki/ibaimoya/manualito/images/anexos/plan-de-proyecto-software/sprint-03.png)

Figura A.4: Tablero del *Sprint* 3.

Se emplearon 15 horas frente a las 12 estimadas, y se completaron todas las tareas previstas.

### *Sprint* 4: Creación de un *frontend* básico funcional

**Duración:** del 23 de abril al 12 de mayo de 2026.

Este *Sprint* se centró en refactorizar el *backend*, aplicando patrones de diseño y buenas prácticas. Por ejemplo, se emplearon patrones como ***Strategy*** y ***Factory*** [[3](https://github.com/ibaimoya/manualito/wiki/Anexos-Bibliograf%C3%ADa#ref-3)]. El primero sirve para encapsular los distintos motores de OCR tras una interfaz común e intercambiarlos sin afectar al resto del sistema, y el segundo para instanciar el motor adecuado según la configuración.

Por otro lado, se implementaron en el flujo de CI herramientas como ***Ruff*** [[4](https://docs.astral.sh/ruff/)] para mejorar la calidad del código.

Sobre esa base, se conectó una interfaz sencilla en HTML (del inglés *HyperText Markup Language*) con la que disponer de una demo y probar el *pipeline* de **extremo a extremo** (E2E, del inglés *End-to-End*).

La primera interfaz web de demostración se muestra en la figura [A.5](#fig-sprints-demofrontendsprint4).

<a name="fig-sprints-demofrontendsprint4"></a>

![Interfaz web de demostración desarrollada para probar el pipeline de extremo a extremo.](https://raw.githubusercontent.com/wiki/ibaimoya/manualito/images/anexos/plan-de-proyecto-software/sprint-04-demo-frontend.png)

Figura A.5: Interfaz web de demostración desarrollada para probar el *pipeline* de extremo a extremo.

En la reunión se debatió acerca del estudio de viabilidad del módulo de TTS y, finalmente, se decidió dejarlo fuera debido a las limitaciones de *hardware* y a la complejidad y la pérdida de calidad en la experiencia de usuario que supondría un sistema de carga y descarga de modelos para gestionar los recursos.

El desglose en tareas junto con los campos asociados a cada una se recoge en la figura [A.6](#fig-sprints-sprint4).

<a name="fig-sprints-sprint4"></a>

![Tablero del Sprint 4.](https://raw.githubusercontent.com/wiki/ibaimoya/manualito/images/anexos/plan-de-proyecto-software/sprint-04.png)

Figura A.6: Tablero del *Sprint* 4.

Se emplearon 20 horas y 40 minutos frente a las 20 estimadas, y se completaron todas las tareas previstas.

### *Sprint* 5: Refinamiento del *backend* y diseño del *frontend*

**Duración:** del 12 de mayo al 26 de mayo de 2026.

Este *Sprint* se centró principalmente en desarrollar la primera versión de una **aplicación web progresiva** (PWA, del inglés *Progressive Web App*) y sentar las bases para mejorarla en futuras iteraciones [[5](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps)].

Adicionalmente, como resultado de haber realizado la demo, se observó que, pese a que el motor ***PaddleOCR*** [[6](https://arxiv.org/abs/2507.05595)] que se estaba utilizando era muy fiable en cuanto a los resultados, era considerablemente lento. Además, su variante adaptada para la ***Unidad de Procesamiento Gráfico*** (GPU, del inglés *Graphics Processing Unit*), con la que se reducía el problema de rendimiento, es muy dependiente de las versiones de CUDA (del inglés *Compute Unified Device Architecture*), *PaddlePaddle* y de los *drivers* de la GPU [[7](https://www.paddlepaddle.org.cn/documentation/docs/en/install/index_en.html)]. Por motivos de compatibilidad, se decidió añadir el motor OCR ***Tesseract*** [[8](https://tesseract-ocr.github.io/tessdoc/Installation.html)] como opción por defecto y haciendo uso de los patrones de diseño aplicados que permiten tener varias opciones configurables [[3](https://github.com/ibaimoya/manualito/wiki/Anexos-Bibliograf%C3%ADa#ref-3)], tras haber sido el mejor motor en promedio en las medidas tomadas en los *benchmarks* realizados.

Por último, se implementó *SonarQube* [[9](https://docs.sonarsource.com/sonarqube-server/analyzing-source-code/ci-integration)] como un paso más de CI con el objetivo de reducir *code smells* [[10](https://docs.sonarsource.com/sonarqube-server/2026.2/user-guide/code-metrics/metrics-definition)] y malas prácticas en el código. Utilizando esta nueva herramienta, en este mismo *Sprint* se aprovechó para corregir la **deuda técnica** [[10](https://docs.sonarsource.com/sonarqube-server/2026.2/user-guide/code-metrics/metrics-definition)] detectada por *SonarQube*.

El desglose en tareas junto con los campos asociados a cada una se recoge en la figura [A.7](#fig-sprints-sprint5).

<a name="fig-sprints-sprint5"></a>

![Tablero del Sprint 5.](https://raw.githubusercontent.com/wiki/ibaimoya/manualito/images/anexos/plan-de-proyecto-software/sprint-05.png)

Figura A.7: Tablero del *Sprint* 5.

Se emplearon 81 horas y 7 minutos frente a las 58 estimadas, y se completaron todas las tareas previstas.

### *Sprint* 6: Finalización del MVP

**Duración:** del 26 de mayo al 13 de junio de 2026.

Este *Sprint* se centró en montar ***una base de datos relacional en PostgreSQL*** [[11](https://www.postgresql.org/about/)], sobre la que almacenar manuales, *assets*, conversaciones, etc.

La parte más importante de este paso se encontraba en crear un **sistema de usuarios**, haciendo especial énfasis en su **seguridad** teniendo en cuenta apartados como **la gestión de sesiones** [[12](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)], o la **protección contra falsificación de peticiones entre sitios web** (CSRF, del inglés *Cross-Site Request Forgery*) [[13](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)] entre otros. Estas medidas se detallan en el apartado «Despliegue y seguridad» del anexo de diseño.

Al mismo tiempo, se puso como objetivo mejorar el *frontend* y la experiencia de usuario mediante iteraciones hasta llegar a tener un **producto mínimo viable** (MVP, del inglés *Minimum Viable Product*) [[14](https://agilealliance.org/glossary/mvp/)], incluyendo apartados como el rendimiento, la flexibilidad y la robustez, tal como se puede ver en el desglose de tareas al ampliar la cantidad de *assets* y formatos soportados o al reducir el tamaño y tiempo de construcción de las imágenes *Docker*.

El desglose en tareas junto con los campos asociados a cada una se recoge en la figura [A.8](#fig-sprints-sprint6).

<a name="fig-sprints-sprint6"></a>

![Tablero del Sprint 6.](https://raw.githubusercontent.com/wiki/ibaimoya/manualito/images/anexos/plan-de-proyecto-software/sprint-06.png)

Figura A.8: Tablero del *Sprint* 6.

Se emplearon 151 horas y 40 minutos frente a las 77 estimadas, y se completaron todas las tareas previstas.

### *Sprint* 7: Preparación del despliegue

**Duración:** del 15 de junio al 30 de junio de 2026.

Este *Sprint* se centró sobre todo en dejar todo preparado para el despliegue de la aplicación. Para ello, se llevó a cabo una fase de **aseguramiento de la calidad** (QA, del inglés *Quality Assurance*) [[15](https://www.iso.org/quality-management/quality-assurance)].

Durante dicha fase, se detectaron principalmente tres problemas:



- El procesamiento de tareas pesadas estaba bloqueando el **bucle de eventos principal de la aplicación**.
- La calidad de los resultados del OCR era, en ocasiones, **insuficiente** para enriquecer las respuestas del LLM
- La aplicación requería de un *hardware* muy específico.



Una vez identificados, se crearon tareas para investigar posibles soluciones, implementarlas y comprobar que corregían los problemas detectados.

La ejecución tareas pesadas se movieron a una **cola de Celery**, utilizando Redis como *broker* de mensajes [[16](https://docs.celeryq.dev/en/stable/getting-started/introduction.html)].

Para mejorar los resultados del OCR, se creó un *pipeline* que aplica un **preprocesado de imagen** específico para cada motor.

Por último, se añadió un arranque adaptativo que detecta la disponibilidad de una GPU NVIDIA y la VRAM libre para recomendar perfiles compatibles del LLM y del OCR.

El desglose en tareas junto con los campos asociados a cada una se recoge en la figura [A.9](#fig-sprints-sprint7).

<a name="fig-sprints-sprint7"></a>

![Tablero del Sprint 7.](https://raw.githubusercontent.com/wiki/ibaimoya/manualito/images/anexos/plan-de-proyecto-software/sprint-07.png)

Figura A.9: Tablero del *Sprint* 7.

Se emplearon 82 horas frente a las 82 estimadas, y se completaron todas las tareas previstas.

### *Sprint* 8: Despliegue de la aplicación

**Duración:** del 1 de julio al 20 de julio de 2026.

Este *Sprint* se centró en crear la infraestructura necesaria para realizar el primer despliegue de *Manualito*, tanto del sitio web de presentación (desplegado en [manualito.dev](https://manualito.dev/)) como de la aplicación a través de *Cloudflare Tunnel* [[17](https://developers.cloudflare.com/tunnel/)] (desplegado a demanda en [app.manualito.dev](https://app.manualito.dev/)).

Como consecuencia de preparar el proyecto para su publicación, se estableció un flujo de trabajo basado en **ramas por entorno** [[18](https://docs.gitlab.com/user/project/repository/branches/strategies/#branch-per-environment)] para organizar el desarrollo, las pruebas y el despliegue de los cambios.

Además, los *runners* de GitLab alojados en la infraestructura de HP SCDS comenzaron a fallar, lo que impedía mantener el flujo de CI e implementar un procedimiento fiable de **despliegue continuo** (CD, del inglés *Continuous Deployment*). Por este motivo, el repositorio principal se migró a GitHub [[19](https://github.com/ibaimoya/manualito)]. Por su parte, GitLab se mantuvo para conservar la trazabilidad del proyecto, por lo que las *issues* se replicaron en ambas plataformas [[20](https://gitlab.com/HP-SCDS/Observatorio/2025-2026/manualito/ubu-manualito)].

El desglose en tareas junto con los campos asociados a cada una se recoge en la figura [A.10](#fig-sprints-sprint8).

<a name="fig-sprints-sprint8"></a>

![Tablero del Sprint 8.](https://raw.githubusercontent.com/wiki/ibaimoya/manualito/images/anexos/plan-de-proyecto-software/sprint-08.png)

Figura A.10: Tablero del *Sprint* 8.

Se emplearon 68 horas y 35 minutos frente a las 75 estimadas, y se completaron todas las tareas previstas.

### *Sprint* 9: Despliegue de la documentación

**Duración:** del 20 de julio al 6 de agosto de 2026.

Este *Sprint* se centró en crear un sitio web en el que publicar la documentación de *Manualito*. Para ello, se utilizó *Starlight*, un tema de documentación basado en *Astro* [[21](https://starlight.astro.build/getting-started/)], para exponer las guías de uso y la documentación técnica del proyecto.

El sitio se desplegó mediante *Cloudflare Workers Static Assets* [[22](https://developers.cloudflare.com/workers/static-assets/)] y se publicó en [docs.manualito.dev](https://docs.manualito.dev/).

Por otro lado, se internacionalizó la interfaz de *Manualito* para que pudiera utilizarse **tanto en español como en inglés**.

El desglose en tareas junto con los campos asociados a cada una se recoge en la figura [A.11](#fig-sprints-sprint9).

<a name="fig-sprints-sprint9"></a>

![Tablero del Sprint 9.](https://raw.githubusercontent.com/wiki/ibaimoya/manualito/images/anexos/plan-de-proyecto-software/sprint-09.png)

Figura A.11: Tablero del *Sprint* 9.

Se emplearon 50 horas y 30 minutos frente a las 53 estimadas, y se completaron todas las tareas previstas.

### *Sprint* 10: Mejora del RAG

**Duración:** del 6 de agosto al 23 de agosto de 2026.

Este *Sprint* se centró en mejorar el RAG de *Manualito*. Para ello, se combinaron las **búsquedas semánticas y textuales**, y se incorporó el nombre del juego a la consulta para interpretar preguntas que no lo mencionaban explícitamente.

Además, se aplicó el filtro de **manuales autorizados** antes de recuperar los fragmentos, para que los documentos que el usuario no podía consultar no ocupasen posiciones entre los resultados.

Por último, se añadió una tarea periódica para mantener el índice de búsqueda sincronizado con PostgreSQL, eliminando las entradas de manuales borrados y repitiendo las indexaciones incompletas.

El desglose en tareas junto con los campos asociados a cada una se recoge en la figura [A.12](#fig-sprints-sprint10).

<a name="fig-sprints-sprint10"></a>

![Tablero del Sprint 10.](https://raw.githubusercontent.com/wiki/ibaimoya/manualito/images/anexos/plan-de-proyecto-software/sprint-10.png)

Figura A.12: Tablero del *Sprint* 10.

Se emplearon 47 horas frente a las 115 estimadas, y se completaron todas las tareas previstas.

### *Sprint* 11: Redacción de la documentación

**Duración:** del 23 de agosto al 17 de septiembre de 2026.

Este *Sprint* se centró en recopilar y completar la documentación redactada durante el desarrollo para preparar la **memoria y los anexos del trabajo de fin de grado**. También se publicaron los estudios de rendimiento del proyecto y se corrigieron pequeños errores e incoherencias detectados al revisar la interfaz y el envío de correos.

El desglose en tareas junto con los campos asociados a cada una se recoge en la figura [A.13](#fig-sprints-sprint11).

<a name="fig-sprints-sprint11"></a>

![Tablero del Sprint 11.](https://raw.githubusercontent.com/wiki/ibaimoya/manualito/images/anexos/plan-de-proyecto-software/sprint-11.png)

Figura A.13: Tablero del *Sprint* 11.

El tiempo dedicado a la memoria y los anexos se repartió entre numerosas sesiones breves, por lo que no se conserva una medición suficientemente precisa de las horas empleadas. Para evitar establecer una cifra reconstruida sin evidencia, no se incluye una estimación del esfuerzo de este *Sprint*.

## Estudio de viabilidad

Una vez planificado el trabajo en el tiempo, queda comprobar que el proyecto se puede realizar. Para ello se analizan los dos apartados que mencionados anteriormente: la **viabilidad económica**, que estima los costes de desarrollo y los contrasta con los beneficios esperables, y la **viabilidad legal**, que revisa las licencias de las herramientas empleadas y el cumplimiento normativo aplicable.

### Viabilidad económica

El presupuesto estima cuánto costaría desarrollar *Manualito* en un entorno empresarial, aunque el proyecto se haya realizado en un contexto académico. Para valorar el trabajo se mantiene la hipótesis de un desarrollador a jornada completa durante el periodo previsto, del 26 de febrero al 17 de septiembre de 2026.

El personal, las amortizaciones y la conexión a internet se prorratean mediante el factor

$204/365$ , correspondiente a los días del periodo y del año 2026. Las cuotas mensuales se convierten primero a su equivalente anual. Así se incluyen los meses parciales sin redondear la duración a meses completos. Los importes se redondean a céntimos antes de sumar las filas de cada tabla.

#### Costes

La estimación reúne el coste de personal, la parte del equipo y las licencias imputada al proyecto, y los gastos de electricidad, conexión y entrega.

**Costes de personal** Se considera un único desarrollador de perfil *junior* a jornada completa. Como referencia mínima se toma el **Salario Mínimo Interprofesional** de 2026, fijado en 17.094,00 € anuales [[23](https://www.boe.es/buscar/act.php?id=BOE-A-2026-3815)]. Esta cantidad sirve como base del presupuesto, sin equipararla al salario de mercado de ese perfil.

Sobre esa base se estima una cotización empresarial del 30.65 %, suponiendo una contratación indefinida. El porcentaje reúne las contingencias comunes (23.60 %), el desempleo (5.50 %), el Mecanismo de Equidad Intergeneracional (0.75 %), el Fondo de Garantía Salarial (0.20 %) y la formación profesional (0.60 %) [[24](https://www.boe.es/eli/es/o/2026/03/30/pjc297)].

Se trata de una aproximación presupuestaria. Una contratación real exigiría comprobar la base mínima del grupo profesional y añadir la cotización por accidentes de trabajo y enfermedades profesionales, cuya tarifa depende de la actividad. Tampoco se contemplan horas extraordinarias ni complementos salariales.

La tabla [A.1](#tabla-costes-personal) recoge la referencia anual y el importe imputado a los 204 días del proyecto.




<a name="tabla-costes-personal"></a>

Tabla A.1. Costes de personal.

| **Concepto** | **Coste (€)** |
| --- | --- |
| Salario bruto anual | 17.094,00 |
| Cotización empresarial anual | 5.239,31 |
| Coste empresarial anual estimado | 22.333,31 |
| Salario bruto del periodo | 9.553,91 |
| Cotización empresarial del periodo | 2.928,27 |
| Total (204 días) | 12.482,18 |




**Costes de componentes *hardware***

El siguiente paso es revisar todos los gastos derivados de componentes *hardware* que se necesitan para desarrollar y probar un producto *software* de este tipo. En este caso es especialmente relevante, ya que a la hora de tratar con modelos IA como los LLM se necesitan ciertas capacidades de computación que idealmente se obtienen de una GPU que cuente con la suficiente potencia.

A continuación se desglosan los componentes y costes asociados que podría tener un equipo con la potencia necesaria [A.2](#tabla-costes-hardware).




<a name="tabla-costes-hardware"></a>

Tabla A.2. Costes de componentes *hardware*.

| **Componente** | **Precio (€)** | **Amortizado (€)** |
| --- | --- | --- |
| Procesador AMD Ryzen 5 7600 | 174,90 | 24,44 |
| GPU NVIDIA RTX 4070 Super | 639,90 | 89,41 |
| Memoria RAM 32 GB DDR5 | 184,98 | 25,85 |
| Placa base AM5 (B850) | 129,90 | 18,15 |
| SSD NVMe PCIe 4.0 1 TB | 154,95 | 21,65 |
| Fuente 750 W 80+ Gold | 112,99 | 15,79 |
| Disipador por aire AM5 | 21,95 | 3,07 |
| Caja ATX | 79,90 | 11,16 |
| Total | 1.499,47 | 209,52 |




Los precios se han consultado en PcComponentes a fecha de 20 de junio de 2026 [[25](https://www.pccomponentes.com/amd-ryzen-5-7600-38-51-ghz-box)] [[26](https://www.pccomponentes.com/zotac-gaming-geforce-rtx-4070-super-twin-edge-12gb-gddr6x-dlss3)] [[27](https://www.pccomponentes.com/kingston-fury-beast-ddr5-6000mhz-32gb-2x16gb-cl30)] [[28](https://www.pccomponentes.com/placa-base-msi-pro-b850-s-wifi6e-atx-am5-pro-ddr5-m-2-dual-lan-rgb)] [[29](https://www.pccomponentes.com/disco-duro-kingston-nv3-1tb-disco-ssd-6000mb-s-nvme-pcie-4-0-m-2-gen4-2280-3d-nand)] [[30](https://www.pccomponentes.com/msi-mag-a750gl-pcie5-750w-80-plus-gold-modular)] [[31](https://www.pccomponentes.com/cooler-master-hyper-212-black-am5-ventilador-cpu-120mm-negro)] [[32](https://www.pccomponentes.com/torre-pc-corsair-3000d-airflow-cristal-templado-usb-3-0-negra)].

Para estimar la parte del equipo consumida durante el proyecto se adopta una amortización lineal con una vida útil de cuatro años (48 meses), valor residual nulo e imputación íntegra durante el periodo considerado. Esta vida útil equivale al coeficiente anual del 25 % recogido para los equipos informáticos en la tabla del impuesto sobre sociedades [[33](https://www.boe.es/buscar/act.php?id=BOE-A-2014-12328)], que se utiliza como referencia. El coste de cada componente se calcula como:

<a name="eq-a-0"></a>

```math
\text{Coste amortizado} = \text{Precio} \times
  \frac{204}{365 \times 4}
```

**Costes de licencias *software***

Otro punto importante es revisar los gastos en licencias de programas, si bien la gran mayoría de *software* utilizado es de código abierto (OSS, del inglés *Open Source Software*), el desarrollo y las pruebas se han realizado sobre *Windows*, lo que requiere una licencia de *Windows 11 Pro* [[34](https://www.microsoft.com/es-es/d/windows-11-pro/dg7gmgf0d8h4)].

Los precios de las licencias de *software* se desglosan en la siguiente tabla [A.3](#tabla-costes-software).




<a name="tabla-costes-software"></a>

Tabla A.3. Costes de las licencias *software*.

| ***Software*** | **Precio (€)** | **Amortizado (€)** |
| --- | --- | --- |
| Windows 11 Pro | 259,00 | 48,25 |
| Total | 259,00 | 48,25 |




Para la licencia se adopta una vida útil de tres años (36 meses), con amortización lineal y valor residual nulo. Es una hipótesis del presupuesto, por lo que el importe imputado se obtiene mediante

$259,00 \times 204/(365 \times 3)$ , que resulta en 48,25 €.

**Otros costes** El consumo eléctrico se aproxima a partir del esfuerzo registrado. Los *Sprints* 0 a 9 suman 535 horas y 2 minutos entre el 26 de febrero y el 6 de agosto, un periodo de 162 días naturales. Para estimar el consumo hasta la entrega se mantiene ese ritmo medio durante los 204 días previstos:

<a name="eq-a-1"></a>

```math
\text{Horas estimadas} =
  \left(535 + \frac{2}{60}\right)
  \times \frac{204}{162}
  \simeq 673,75
```

Suponiendo que el equipo se utiliza durante esas horas, con una potencia media de 250 W y un precio de 0,15 €/kWh [[35](https://www.ocu.org/vivienda-y-energia/gas-luz/informe/precio-luz)], el coste estimado es de 25,27 €. De ese importe, 20,06 € corresponden al esfuerzo ya registrado y 5,21 € a la prolongación del mismo ritmo hasta la entrega. Esta aproximación no equivale a una medición del consumo ni añade horas al registro de los *Sprints*.

Para la conexión a internet se conserva una cuota de 30 € mensuales [[36](https://www.jazztel.com/ofertas-fibra/fibra-1gb)] y se imputa al proyecto un 30 % del uso, al compartirla con actividades personales. Aplicando el mismo periodo que al resto del presupuesto, el cálculo es

$30 \times 12 \times 204/365
\times 0,30 = 60,36$ €.

La impresión y encuadernación se estiman en 50 € como gasto puntual. Para el registro del dominio *manualito.dev* se reserva una anualidad de 12 €.

Todo esto se desglosa en la tabla [A.4](#tabla-otros-costes).




<a name="tabla-otros-costes"></a>

Tabla A.4. Otros costes.

| **Concepto** | **Coste (€)** |
| --- | --- |
| Consumo eléctrico | 25,27 |
| Conexión a internet | 60,36 |
| Impresión y encuadernación de la memoria | 50,00 |
| Dominio web | 12,00 |
| Total | 147,63 |




**Costes operativos** Además de los costes de desarrollo, mantener la aplicación disponible de forma continuada tendría asociados costes operativos mensuales. Estos costes dependerían principalmente del uso real: número de usuarios activos, mensajes procesados, modelo LLM, almacenamiento de manuales y *assets* e infraestructura de despliegue.

Durante el proyecto se ha utilizado el plan gratuito de Resend, sin coste alguno. El envío está sujeto a los límites diarios y mensuales de ese plan [[37](https://resend.com/pricing)].

Por este motivo, no se fija una cifra cerrada para dichos costes en esta fase del proyecto. Al depender directamente del uso real de la aplicación, deberían estimarse mediante pruebas de carga y métricas de uso antes de ofrecer el servicio de forma continuada.

Hay que tener en cuenta que estos costes condicionarían tanto los límites de uso de cada plan como el precio final de las suscripciones.

**Coste efectivo del proyecto** Una vez estimados los costes de personal, *hardware*, *software* y otros gastos asociados, se obtiene el coste imputado al desarrollo del proyecto. En este cálculo no se incluye el coste completo de adquisición del equipo, sino únicamente la parte amortizada correspondiente a los 204 días previstos, ya que dicho equipo podría seguir utilizándose una vez finalizado el proyecto.

El total de coste imputado al proyecto se desglosa en la tabla [A.5](#tabla-coste-imputado-proyecto).




<a name="tabla-coste-imputado-proyecto"></a>

Tabla A.5. Coste imputado al proyecto.

| **Concepto** | **Coste (€)** |
| --- | --- |
| Costes de personal | 12.482,18 |
| Costes de *hardware* | 209,52 |
| Costes de *software* | 48,25 |
| Otros costes | 147,63 |
| Total | 12.887,58 |




Con este dato, ya podemos estimar los beneficios que podemos obtener con el producto.

#### Beneficios

Esta aplicación **no está pensada para ser comercializada**, principalmente porque su código fuente ha sido publicado y, adicionalmente, se han detallado los mecanismos de seguridad que se usan en ella. Por este motivo, sería imprudente, no solo comercializar la aplicación a corto plazo, sino incluso desplegarla fuera del contexto académico con el objetivo de utilizar datos reales de usuarios.

Dicho esto y una vez se han comprendido los riesgos, sí que se podría llegar a comercializar la aplicación en una segunda fase, tras haber cambiado y mejorado los sistemas actuales de seguridad para corregir vulnerabilidades y tras haber pasado las auditorías de seguridad necesarias.

En este caso, se distribuiría bajo un modelo de ***software* como servicio** (SaaS, del inglés *Software as a Service*) [[38](https://doi.org/10.6028/NIST.SP.800-145)] en el que se ofrecerían planes tanto para acceder a mejores modelos LLM, como para aumentar los límites de mensajes diarios por cuenta. En cualquier caso, los datos y *assets* se guardarían en la nube.

Si se llegase a comercializar se plantearían tres tipos de suscripciones mensuales detallados en la tabla [A.6](#tabla-suscripciones).




<a name="tabla-suscripciones"></a>

Tabla A.6. Planes de suscripción.

|  | **Aprendiz** | **Estratega** | **Gran Maestro** |
| --- | --- | --- | --- |
| Precio mensual | Gratis | 4,99 € | 9,99 € |
| Juegos patrocinados | Sí | No | No |
| Modelo LLM | granite3.3:2b | gemma4:e4b | gemma4:e4b |
| Mensajes diarios | 20 | 200 | Ilimitados |
| Manuales | 5 | 50 | Ilimitados |
| Almacenamiento | 100 MB | 2 GB | 20 GB |
| Soporte | Comunidad | Correo | Prioritario |




### Viabilidad legal

*Manualito* combina código propio con bibliotecas, modelos y recursos visuales de terceros, cuyo uso y distribución están sujetos a las condiciones de sus respectivas licencias.

#### *Software*

El código de *Manualito* se publica bajo la **licencia MIT**, recogida en el archivo `LICENSE` del repositorio [[39](https://github.com/ibaimoya/manualito/blob/main/LICENSE)]. Esta licencia permite utilizar, estudiar, modificar y distribuir el programa, incluso con fines comerciales, siempre que se conserven el aviso de autoría y el texto de la licencia en las copias o partes sustanciales del código. De este modo, otras personas pueden adaptar la aplicación a sus necesidades sin tener que solicitar un permiso individual para cada uso [[40](https://opensource.org/license/mit)].

La elección de MIT se aplica al código propio y no sustituye las licencias de las dependencias. Para conocer qué condiciones acompañan a la aplicación se han revisado las versiones declaradas en el proyecto y sus fuentes oficiales. La tabla [A.7](#tabla-licencias-componentes) recoge los componentes principales, con su función y la licencia de cada componente. En las bibliotecas que incorporan otros componentes, la licencia principal se completa con los avisos de esos materiales.




<a name="tabla-licencias-componentes"></a>

Tabla A.7. Licencias de los componentes principales.

| Componente | Versión | Uso | Licencia |
| --- | --- | --- | --- |
| FastAPI | 0.141.1 | Atención de peticiones. | MIT [[41](https://raw.githubusercontent.com/fastapi/fastapi/0.141.1/LICENSE)] |
| React | 19.2.8 | Interfaz del navegador. | MIT [[42](https://raw.githubusercontent.com/react/react/v19.2.8/LICENSE)] |
| SQLAlchemy | 2.0.51 | Acceso a los datos. | MIT [[43](https://raw.githubusercontent.com/sqlalchemy/sqlalchemy/rel_2_0_51/LICENSE)] |
| Psycopg | 3.3.4 | Comunicación con PostgreSQL. | LGPL 3.0 [[44](https://raw.githubusercontent.com/psycopg/psycopg/3.3.4/LICENSE.txt)] |
| PostgreSQL | 18.4 | Persistencia de datos. | PostgreSQL [[45](https://www.postgresql.org/about/licence/)] |
| Redis | 8.10.0 | Colas y coordinación de tareas. | AGPL 3.0, RSAL 2 o SSPL 1, a elección [[46](https://raw.githubusercontent.com/redis/redis/8.10.0/LICENSE.txt)] |
| Celery | 5.6.3 | Tareas en segundo plano. | BSD, tres cláusulas [[47](https://raw.githubusercontent.com/celery/celery/v5.6.3/LICENSE)] |
| Chroma | 1.5.9 | Índice de vectores. | Apache 2.0 [[48](https://raw.githubusercontent.com/chroma-core/chroma/1.5.9/LICENSE)] |
| Sentence Transformers | 5.7.0 | Representación vectorial del texto. | Apache 2.0 [[49](https://raw.githubusercontent.com/huggingface/sentence-transformers/v5.7.0/LICENSE)] |
| Ollama | 0.32.6 | Ejecución de los modelos de lenguaje. | MIT [[50](https://raw.githubusercontent.com/ollama/ollama/v0.32.6/LICENSE)] |
| PaddleOCR | 3.7.0 | Reconocimiento de texto. | Apache 2.0 [[51](https://raw.githubusercontent.com/PaddlePaddle/PaddleOCR/v3.7.0/LICENSE)] |
| PaddlePaddle | 3.3.1 | Modelos de PaddleOCR. | Apache 2.0 para la biblioteca [[52](https://raw.githubusercontent.com/paddlepaddle/paddle/v3.3.1/LICENSE)] |
| Tesseract | No fijada | Reconocimiento alternativo de texto. | Apache 2.0 [[53](https://raw.githubusercontent.com/tesseract-ocr/tesseract/main/LICENSE)] |
| pypdfium2 | 5.12.1 | Lectura de documentos *Portable Document Format* (PDF). | Apache 2.0 o BSD, tres cláusulas, para su código [[54](https://pypdfium2.readthedocs.io/en/stable/readme.html#licensing)] |
| Pillow | 12.3.0 | Lectura de imágenes. | MIT-CMU [[55](https://raw.githubusercontent.com/python-pillow/Pillow/12.3.0/LICENSE)] |
| OpenCV, paquete Python | 4.10.0.84 | Preparación de imágenes. | Apache 2.0 para OpenCV y MIT para su empaquetado [[56](https://github.com/opencv/opencv-python#licensing)] |
| Caddy | 2.11.4 | Servidor de la interfaz y *proxy* inverso. | Apache 2.0 [[57](https://raw.githubusercontent.com/caddyserver/caddy/v2.11.4/LICENSE)] |
| Mailpit | 1.30.6 | Servidor de correo local. | MIT [[58](https://raw.githubusercontent.com/axllent/mailpit/v1.30.6/LICENSE)] |
| Flower | 2.0.1 | Supervisión de tareas. | BSD, tres cláusulas [[59](https://raw.githubusercontent.com/mher/flower/v2.0.1/LICENSE)] |




La versión de Tesseract depende del paquete instalado al construir la imagen, por lo que debe concretarse junto con la versión final que se entregue. En la fila de OpenCV se indica la versión del paquete `opencv-contrib-python` que utiliza la aplicación.

Las licencias MIT y Apache, junto con las variantes **BSD** (del inglés *Berkeley Software Distribution*), permiten reutilizar y distribuir las bibliotecas conservando sus avisos. Apache 2.0 exige también señalar los archivos modificados y mantener las atribuciones de un archivo `NOTICE` cuando forme parte de la distribución original [[40](https://opensource.org/license/mit)] [[60](https://www.apache.org/licenses/LICENSE-2.0)] [[61](https://opensource.org/license/bsd-3-clause)]. Por tanto, publicar el código de *Manualito* bajo MIT es compatible con mantener esos componentes bajo sus propias condiciones.

Algunas bibliotecas añaden requisitos cuando se entregan dentro de la aplicación. Por ejemplo, Psycopg utiliza la **licencia pública general reducida** (LGPL, del inglés *GNU Lesser General Public License*), que permite combinar la biblioteca con código de otra licencia, pero exige conservar sus avisos y cumplir las condiciones de acceso al código y sustitución de la biblioteca que correspondan al modo de distribución [[44](https://raw.githubusercontent.com/psycopg/psycopg/3.3.4/LICENSE.txt)]. Esta distinción importa si se entrega una imagen Docker con las dependencias ya instaladas, porque no contiene solo el código propio. OpenCV y PDFium también incorporan materiales con avisos adicionales, que deben acompañar a los componentes que se distribuyan [[56](https://github.com/opencv/opencv-python#licensing)] [[54](https://pypdfium2.readthedocs.io/en/stable/readme.html#licensing)].

Redis 8 permite escoger entre *GNU Affero General Public License* (AGPL), *Redis Source Available License* (RSAL) y *Server Side Public License* (SSPL). En *Manualito* se utiliza como un servicio independiente, de modo que su presencia no obliga por sí sola a cambiar la licencia del código propio. No obstante, la opción elegida debe respetarse al distribuir Redis o modificarlo, y el uso de una versión modificada a través de la red puede añadir obligaciones de acceso a su código [[46](https://raw.githubusercontent.com/redis/redis/8.10.0/LICENSE.txt)].

**Modelos**

Los modelos que ejecuta la aplicación tienen condiciones distintas de las bibliotecas que los cargan. Por ello, la licencia MIT de Ollama no determina la de los modelos de lenguaje, del mismo modo que la licencia de Sentence Transformers no sustituye la del modelo utilizado para representar el texto. La tabla [A.8](#tabla-licencias-modelos) recoge los modelos configurados para estas funciones.




<a name="tabla-licencias-modelos"></a>

Tabla A.8. Licencias de los modelos configurados en la aplicación.

| Modelo | Uso | Licencia |
| --- | --- | --- |
| Granite 3.3 2B | Generación de respuestas en el perfil de menor consumo. | Apache 2.0 [[62](https://huggingface.co/ibm-granite/granite-3.3-2b-instruct/blob/main/README.md)] |
| Gemma 4 E4B | Generación de respuestas y corrección de texto en el perfil de mayor capacidad. | Apache 2.0 [[63](https://ai.google.dev/gemma/apache_2)] |
| Multilingual E5 Small | Representación del texto para la búsqueda semántica. | MIT [[64](https://huggingface.co/intfloat/multilingual-e5-small/blob/main/README.md)] |




**Herramientas de desarrollo**

Las herramientas utilizadas para construir, probar o desplegar el proyecto tampoco tienen por qué compartir una licencia. TypeScript utiliza Apache 2.0, mientras que Vite se distribuye bajo MIT. El código de Docker Compose utiliza Apache 2.0, aunque Docker Desktop y los servicios alojados tienen sus propias condiciones de uso [[65](https://raw.githubusercontent.com/microsoft/TypeScript/v6.0.3/LICENSE.txt)] [[66](https://raw.githubusercontent.com/vitejs/vite/v8.2.1/packages/vite/LICENSE.md)] [[67](https://raw.githubusercontent.com/docker/compose/v2.40.3/LICENSE)] [[68](https://www.docker.com/legal/docker-subscription-service-agreement/)]. Terraform 1.15.8 emplea la *Business Source License* (BSL), con un permiso adicional que limita determinados usos competitivos, mientras que el proveedor de Cloudflare 5.23.0 se publica bajo Apache 2.0 [[69](https://raw.githubusercontent.com/hashicorp/terraform/v1.15.8/LICENSE)] [[70](https://raw.githubusercontent.com/cloudflare/terraform-provider-cloudflare/v5.23.0/LICENSE)]. Estas condiciones afectan a las herramientas, sin convertirse automáticamente en la licencia del código que se desarrolla con ellas.

La variante de procesamiento con una GPU de NVIDIA incorpora, además, componentes sujetos a los acuerdos de CUDA y cuDNN (del inglés *CUDA Deep Neural Network*). Estos acuerdos permiten utilizar las bibliotecas y redistribuir determinadas partes bajo sus condiciones, por lo que deben revisarse los componentes incluidos cuando se prepare una imagen que las contenga [[71](https://docs.nvidia.com/cuda/archive/11.8.0/eula/index.html)] [[72](https://docs.nvidia.com/deeplearning/cudnn/archives/cudnn-896/sla/index.html)].

**Servicios externos**

La búsqueda de juegos utiliza el catálogo de *BoardGameGeek* y muestra la atribución «Powered by BoardGameGeek» cuando se consulta. Para aplicaciones no comerciales, el proveedor permite normalmente el acceso gratuito, sujeto al registro y la autorización de uso de su interfaz de programación de aplicaciones (API, del inglés *Application Programming Interface*) y a la inclusión del logo de atribución enlazado [[73](https://boardgamegeek.com/using_the_xml_api)].

Para entregar los correos de verificación y recuperación de cuentas en el despliegue público se utiliza Resend. A diferencia de Mailpit, que recoge los mensajes en el entorno local, este proveedor recibe la dirección del destinatario y el contenido del correo, que incluye el nombre de usuario y el enlace temporal para completar la operación. No recibe los manuales ni las conversaciones mediante este envío. Su uso se rige por las condiciones del servicio, no por la licencia del código de *Manualito* [[74](https://resend.com/legal/terms-of-service)].

**Tratamiento de datos personales**

El envío de estos mensajes incorpora a Resend como encargado del tratamiento. Su acuerdo de tratamiento de datos establece las condiciones del servicio y las cláusulas contractuales tipo para las transferencias internacionales [[75](https://resend.com/legal/dpa)]. Según la información del proveedor, los mensajes y registros se almacenan en Estados Unidos, aunque se elija una región europea para enviarlos. Los planes Free, Pro y Scale conservan los correos y registros durante 30 días, mientras que Enterprise permite acordar otros plazos [[76](https://resend.com/security/gdpr)].

Al compartir un manual, el usuario puede decidir si muestra su nombre o aparece como «Anónimo», que es la opción por defecto. Esta elección oculta el nombre en el manual y en las fuentes de las respuestas, pero mantiene la cuenta asociada para comprobar la propiedad y los permisos. Tampoco elimina datos que puedan estar escritos en las páginas. Por ello, no constituye una anonimización completa de los datos personales [[77](https://www.aepd.es/preguntas-frecuentes/0-conceptos-basicos/FAQ-0005-sobre-los-datos-anonimizados)] ni modifica los derechos necesarios para subir y compartir el documento.

#### Documentación

La memoria y sus anexos se han redactado en LaTeX y se distribuyen bajo la licencia MIT, al igual que el código y la documentación del repositorio de *Manualito*. Esta licencia permite consultar, modificar y compartir la documentación siempre que se conserven el aviso de autoría y el texto de la licencia [[39](https://github.com/ibaimoya/manualito/blob/main/LICENSE)] [[40](https://opensource.org/license/mit)].

#### Imágenes y otros recursos

Las tipografías de la interfaz, entre ellas Inter, Manrope y JetBrains Mono, se distribuyen bajo la *Open Font License* (OFL). Esta licencia permite incluirlas en la aplicación conservando sus avisos y no se aplica al contenido escrito con ellas. Los iconos de Lucide utilizan la licencia ISC y conservan también avisos MIT de los iconos procedentes de Feather, de modo que sus atribuciones deben mantenerse junto a los recursos que se distribuyan [[78](https://openfontlicense.org/documents/OFL.txt)] [[79](https://lucide.dev/license)].

Los recursos propios se publican bajo la licencia MIT, pero los logotipos y otros elementos de terceros conservan sus propias condiciones de uso, aunque aparezcan en los diagramas o las capturas de la memoria.

Los usuarios deben disponer de los derechos necesarios sobre los manuales que suban y compartan, sin perjuicio de las obligaciones legales de quien gestione el servicio.

#### Resumen

La tabla [A.9](#tabla-licencias-entrega) reúne las condiciones de los materiales propios que acompañan a la entrega, a los que se añaden las licencias de terceros descritas anteriormente.




<a name="tabla-licencias-entrega"></a>

Tabla A.9. Condiciones de distribución de los materiales del proyecto.

| Material | Licencia o régimen | Condición principal |
| --- | --- | --- |
| Código propio | MIT | Conservar el aviso de autoría y la licencia. |
| Documentación del programa | MIT | Conservar el aviso de autoría y la licencia. |
| Memoria, diagramas y capturas propios | MIT | Conservar el aviso de autoría y la licencia, respetando los elementos de terceros incluidos. |
