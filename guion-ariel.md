Guion presentacion ariel:

Ya vimos que hace FS y qué problemas soluciona pero…

¿Cómo fue construido?

El sistema se encuentra dividido en 2 parte principales:

Por un lado está el frontend, que es todo aquello que ven y con lo que interactúan tanto los candidatos como los reclutadores. Con el objetivo de realizar interfaces dinámicas y de facil mantenimiento optamos por utilizar REact en combinación con TypeScript para su elaboración.

Por otro lado esta el Backend, este es el encargado de todo lo que ocurre tras bambalinas. Gestion de vacantes, realización de entrevistas y evaluación de perfiles. En este caso, necesitabamos un lenguaje optimizado para la realización de múltiples entrevistas al mismo tiempo. Es por esto que nos decidimos por Go.

Para el almacenamiento de datos y archivos utilizamos PostgreSQL y Amazon S3 respectivamente.

Finalmente, hicimos uso de multiples servicios externos como Open AI para realización de entrevistas, transcripcion de respuestas de candidatos y la evaluacion de sus perfiles. Tambien se usa TAvus en combinacion con Daily para la generacion del personaje entrevistador en tiempo real que vieron en la entrevista de martín. Y CopyLeaks para llevar adelante el analisis de las respuestas trascriptas del candidato.

Todo esto se encuentra desplegado en AWS LightSail un servicio de amazón que permite el despliegue en la nube. Nos decidimos por esta opcion por su sencilla configuracion inicial e integracion con despliegue automatico y por su desglose trazable de costos.


A lo largo del desarrollo optamos por trabajar con un enfoque incremental e iterativo de a ciclos de 1 semana, las cuales terminaban con una demostración técnica a los directores del proyecto y una posterior reunion privada del equipo para ajustar el rumbo de acuerdo al feedback recibido.

A su vez, con el proposito de simplificar la incorporacion de funcionalidades y su puesta a prueba de forma aislada se siguieron los principios de arquitectura hexagonal

Finalmente, en pos de mantener la calidad general del proyecto durante toda la elaboracion del proyecto, seguimos la metodología del desarrollo guiado por pruebas y configuramos un proceso de integración continua, el cual las ejecuta automáticamente cada vez que se realizan cambios en el código, facilitando una detección temprana de errores.

Pero durante este último año no fue todo exactamente sobre ruedas…

Nos enfrentamos a diversos desafios que nos llevaron a tomar decisiones y adaptarnos.

Primero que nada, trabajar con un evaluador con inteligencia artificial. Si bien se puede considerar como algo poco frecuente, los agentes de IA son vulnerables a sufrir alucinaciones y en consecuencia, a cometer errores groseros. Y eso no es lo peor, siempre existe la posibilidad de que se tengan sesgos al momento de tomar decisiones o evaluar, lo que puede llevar a que se prioricen algunos candidatos por cuestiones de género o incluso raciales. Es por eso que FS no una solucion completamente automatizada, es una herramienta que brinda la informacion necesaria al reclutador, y deja siempre la decisión final en sus manos.

Por otro lado, trabajamos constantemente con informacion privada de los candidatos. Por este motivo tuvimos que prestar especial atencion a la proteccion de estos datos, implementendo mecanismos tanto de control de acceso como de almacenamiento seguro.

Finalmente, en reiteradas ocaciones nos vimos llevados a tomar decisiones guiadas por el presupuesto. Un ejemplo de esto fue cambiar nuestro plan inicial de contar con 2 entornos de despliegue, uno de pruebas y otro de producción, por único entorno principal.

Otro desafío fue coordinar las distintas disponibilidades del equipo durante el año. Para sostener el avance, fuimos ajustando prioridades y redistribuyendo tareas según la disponibilidad de cada uno.
