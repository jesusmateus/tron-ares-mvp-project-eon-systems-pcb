# **Tron: Ares, Capítulo III: la función mitocondrial.**

Tengo poco más de dos años descubriendo, entendiendo y actualizando todo lo relacionado con la función mitocondrial y qué información (alimento) debemos proporcionarle para hacer funcionar nuestros 11 sistemas. Esta serie de artículos no podía ser la excepción. La tecnología de emulación cerebral de [Eon Systems PBC](https://www.linkedin.com/preload/?_bprMode=vanilla#) (2026) no solo ha demostrado la viabilidad de replicar la actividad de \~140 mil neuronas en un entorno virtual, sino que sentó las bases para preguntarnos si los procesos celulares más fundamentales \-como la producción de energía en las mitocondrias- pueden ser también "digitalizados".

A continuación, te presento un análisis detallado de cómo se reinterpretaría la función mitocondrial, los fundamentos matemáticos y computacionales para su simulación, y las soluciones a los conflictos que surgen en el proceso.

## **La mitocondria. De la endosimbiosis biológica a la digital.**

Las mitocondrias son orgánulos de origen procariota que, según la teoría endosimbiótica (Margulis, 1967), fueron incorporados por células eucariotas ancestrales hace aproximadamente 2 mil millones de años, estableciendo una relación simbiótica que permitió la producción eficiente de energía a través de la respiración aeróbica. Aimar-Beourton M (2002), en su publicación "[Virtual mitochondria: metabolic modelling and control](https://yeastgenome.org/reference/S000141447)". Molecular Biology Reports 29, lo describe de esta forma:

Dentro de la célula eucariota, las mitocondrias son orgánulos internos de origen procariota, responsables del suministro de energía en la célula. El control de la producción de ATP mitocondrial es un problema complejo con diferentes patrones según los distintos tejidos y órganos.

En el contexto de endosimbiosis digital (el centro de este artículo), este concepto se reinterpreta como la integración de módulos computacionales autónomos dentro de un sistema de software más amplio, donde cada módulo (mitocondria digital) es un agente independiente que procesa información (metabolitos digitales) y genera un producto energético (ATP digital) que alimenta el resto del sistema.

## **Reinterpretación de la función mitocondrial en un Entorno Digital.**

### **Paradigma de la célula digital.**

En marzo de 2026, un equipo internacional logró recrear paso a paso el [universo interno de un organismo sintético mediante simulación con IA](https://www.infobae.com/america/ciencia-america/2026/03/13/cientificos-crearon-la-primera-celula-digital-simulada-molecula-a-molecula/), ofreciendo una visión sin precedentes de cómo las células procesan información a nivel molecular. El gemelo digital celular permite simular cómo se comporta una célula en su interacción con otras o con el ambiente. La plataforma [Virtual Based Assay](https://www.sciencedirect.com/science/article/pii/S0887233317302618) (VCBA) ha demostrado su capacidad para simular concentraciones intracelulares e intramitocondriales en función del tiempo, permitiendo interpretar curvas de concentración-respuesta in vitro.

### **La mitocondria como procesador de energía digital.**

La función mitocondrial en el mundo biológico se basa en la fosforilación oxidativa. Esto es un proceso que convierte glucosa y oxígeno en ATP mediante la acción de la cadena de transporte de electrones y la ATP sintasa. En un entorno digital, este proceso se reinterpreta como un algoritmo computacional que:

* Procesa entrada de datos (representando metabolitos como glucosa, piruvato, NADH)  
* Ejecuta una secuencia de operaciones matemáticas (modelando las reacciones enzimáticas).  
* Genera una salida de datos (representando moléculas de ATP, calor y subproductos).

Schmitz JPJ, (2011), en "[Computacional Modeling of Mitochondrial Energy Transduction](https://pmc.ncbi.nlm.nih.gov/articles/PMC4051289/)". PMC describe un corto ejemplo:

Los modelos actuales permiten la simulación detallada de muchos procesos moleculares en la vía, incluida la oxidación de la acetil-coenzima A en el ciclo de Krebs...

### **Fundamentos matemáticos y físicos de la mitocondrial digital.**

**Ecuaciones cinéticas de Michaelis-Menten Digitalizadas.**

La velocidad de reacción enzimática sigue la ecuación de Michaelis-Menten:

**v \= (V\_max · \[S\]) / (K\_m \+ \[S\])**

En el dominio digital, cada enzima mitocondrial se modela como una función matemática que opera sobre variables de estado discretas o continuas, con parámetros *V*\_*max* (velocidad máxima) y *K*\_*m* (afinidad enzimática) obtenidos de la literatura bioquímica. En otra oportunidad abordaré con mayor detalle cada elemento anterior y a continuación.

**Modelado del Potencial de Membrana Mitocondrial (ΔΨm).**

El potencial de membrana mitocondrial es fundamental para la producción de ATP. Su dinámica se describe mediante la ecuación de **Goldman-Hodgkin-Katz (GHK)** extendida:

**ΔΨm \= (RT / zF) · ln(\[K⁺\]out / \[K⁺\]in)**

*O si prefieres, aquí está la verdadera ecuación de Goldman-Hodgkin-Katz (GHK) para múltiples iones (que es la correcta para mitocondrias complejas):*

**ΔΨm \= (RT / F) · ln( (P\_K\[K⁺\]out \+ P\_Na\[Na⁺\]out \+ P\_Cl\[Cl⁻\]in) / (P\_K\[K⁺\]in \+ P\_Na\[Na⁺\]in \+ P\_Cl\[Cl⁻\]out) )**

En simulación, esta ecuación se resuelve mediante integración numérica en cada paso de tiempo (Δt), con valores típicos de Δt entre 0.1 y 1 ms.

Nuestro objetivo es continuar desarrollando el modelado de la fosforilación oxidativa en diferentes tejidos, modelar otras partes del metabolismo mitocondrial e incluir esta mitocondria virtual en una célula virtual.

([Aimar-Beurton M, (2002](https://yeastgenome.org/reference/S000141447)).

**Algoritmos de Simulación Estocástica para eventos raros.**

Eventos como la apertura del poro de transición de permeabilidad mitocondrial (mPTP) o la liberación de citocromo c (apoptosis) ocurren de manera probabilística. Se implementan mediante:

* Algoritmo de Gillespie, simulación estocástica exacta para reacciones químicas con bajo número de moléculas.  
* Método de Langevin, aproximación continua estocástica para sistemas con mayor escala.

Un nivel molecular/atómico con modelado estocástico (Gillespie) de la transferencia de electrones y protones en los complejos de la cadena respiratoria.

("[Virtual Mitochondrion](https://biosynsys2016.sciencesconf.org/browse/author31ab.html?authorid=410645)" project, Biosynsys 2016.)

**Ecuaciones de Difusión- Reacción para especies químicas.**

La concentración de especies químicas (ATP, ADP, NADH, etc.) en la matriz mitocondrial y el espacio intermembrana sigue la ecuación de difusión-reacción.

**∂C/∂t \= D∇²C \+ R(C, t)**

Donde:

* *C* es la concentración de la especie.  
* *D* es el coeficiente de difusión (medido en μm²/s).  
* *R*(*C*,*t*) es el término de reacción (producción/consumo).  
* ∇2 es el operador laplaciano en 3D.

En simulaciones digitales, esta ecuación se resuelve mediante diferencias finitas o elementos finitos sobre una malla 3D que representa la geometría mitocondrial.

### **Tecnologías actuales de simulación mitocondrial.**

**Mitochondrio: una simulación en Unity.**

En 2025, se desarrolló [Mitochondrio](https://journals.physiology.org/doi/abs/10.1152/physiol.2025.40.S1.0583), una aplicación que simula la dinámica de redes mitocondriales en una sola célula, programada en Unity (plataforma especializada en creación de juegos 3D) y desarrollada por [Jeffrey Stuart](https://journals.physiology.org/authored-by/Stuart/Jeffrey), [Ben Wiebe](https://journals.physiology.org/authored-by/Wiebe/Ben) y [Rodrigo Vega Jimenez](https://journals.physiology.org/authored-by/Vega+Jimenez/Rodrigo); la simulación permite ajustar parámetros como densidad inicial, probabilidad de fusión, probabilidad de fisión y velocidad de movimiento mitocondrial, con las mitocondrias ancladas a un citoesqueleto virtual.

**Gemelos digitales de célula completa con redes mitocondriales.**

Para ese mismo año, Eric Arkfeld, Zichen Wang, Hiroyuki Hakozaki y Johannes Schöneberg presentaron "[Whole-cell particle-based digital twin simulations from 4D lattice light-sheet microscopy data](https://www.biorxiv.org/content/10.1101/2025.04.09.647865v1.full.pdf)", un marco para realizar simulaciones de gemelos digitales de célula completa que integran datos de microscopía 4D (x, y, z, t; tal como se muestra en la imagen a continuación) con modelado de reacción-difusión basado en partículas. Utilizando imágenes de células Cal27, construyeron gemelos digitales que incorporan redes mitocondriales, redes de microtúbulos (del que hablaremos en la próxima entrega), motores de dineína y cinesina, la membrana plasmática y el núcleo.

Minimizar imagen

Editar imagen

Borrar imagen

![4D x, y, z, t.][image1]

Nuestras simulaciones reproducen con precisión la dinámica mitocondrial observada experimentalmente bajo condiciones de despolimerización farmacológica de microtúbulos y reproducen la respuesta mitocondrial a perturbaciones intermedias sin reparametrización explícita.

**Dinámica mitocondrial virtual en neuronas.**

2025 fue tremendo año, y [Communications Biology](https://www.nature.com/articles/s42003-025-08728-y) comunicó un modelo de dinámica celular virtual para simulaciones cuantitativas espaciotemporales de la dinámica mitocondrial dentro de axones. El modelo integra interacciones de componentes clave del citoesqueleto y proporciona un marco integral para el modelado de células virtuales específicas de neuronas.

### **¿Cómo se digitaliza una mitocondria? Vamos al paso a paso.**

Como primer paso tenemos el escaneo de adquisición de datos estructurales. Como técnica se usa microscopía electrónica de barrido (SEM, visto en artículos anteriores) o microscopía de luz de hoja de luz (LLSM) 4D. Su producto es un conjunto de datos volumétrico con resolución nanométrica (tal como lo vimos en la mosca), de la mitocondria, incluyendo sus crestas (cristae), matriz, membrana interna y externa, y espacio intermembrana.

Reconstrucción 3D y segmentación. Algoritmos: redes neuronales convolucionales (CNN) entrenadas para segmentación de orgánulos. ¿Cuál es el producto? Una malla 3D de mitocondria, similar al conectoma neuronal pero para un orgánulo. El siguiente paso es la Asignación de parámetros bioquímicos, cuya fuente de datos como BRENDA, KEGG y la literatura científica. Sus parámetros incluidos son: *Km*, *Vmax*, concentraciones enzimáticas, coeficientes de difusión, constantes de equilibrio.

Implementación de modelo matemático. Como plataforma usa Virtual Cell, Copasi, o entornos personalizados en Python/Cpp. Su métodos numéricos: integradores de ecuaciones diferenciales ordinarias (ODE) o estocásticas (SDE). Por último, validación del modelo, una comparación entre la simulación vs datos experimentales: consumo de oxígeno, producción de ATP, potencial de membrana... ¿Su criterio de éxito? Un error relativo \<10% en condiciones fisiológicas estándar, tal como lo desarrollan sus autores [Andrew P Worth](https://pubmed.ncbi.nlm.nih.gov/?term=Worth+AP&cauthor_id=28911986), [Jochem Louisse](https://pubmed.ncbi.nlm.nih.gov/?term=Louisse+J&cauthor_id=28911986), [Peter Macko](https://pubmed.ncbi.nlm.nih.gov/?term=Macko+P&cauthor_id=28911986), [J V Sala Benito](https://pubmed.ncbi.nlm.nih.gov/?term=Sala+Benito+JV&cauthor_id=28911986) y [Alicia Paini](https://pubmed.ncbi.nlm.nih.gov/?term=Paini+A&cauthor_id=28911986) sobre el [VCBA](https://pubmed.ncbi.nlm.nih.gov/28911986/):

El ensayo basado en células virtuales (VCBA) se ha desarrollado para simular concentraciones intracelulares en función del tiempo, y puede usarse para interpretar curvas de concentración-respuesta in vitro.

### **Si el ser es originalmente digital, ¿por qué requeriría una reconstrucción de la mitocondria desde cero?**

Agradezco tu paciencia porque habrás llegado hasta aquí pensando "¿para qué?" si es digital. Llegamos a la pregunta más profunda. Si aceptamos la hipótesis de que el universo es fundamentalmente información (un "computador cuántico"), entonces la mitocondria biológica sería una implementación particular de un algoritmo energético universal. Reconstruirla "desde cero" implica (conjugado en presente):

**Identificación de los principios de optimización energética.**

La mitocondria biológica evolucionó para maximizar la producción de ATP por unidad de sustrato y minimizar la producción de especies reactivas de oxígeno (ROS). En un entorno digital, esto se traduce en un problema de optimización multiobjetivo:

* Maximizar: ATP producido.  
* Minimizar ROS producidos  
* Sujeto a: restricciones termodinámicas y estequiométricas.

**Síntesis de un sistema de producción de ATP artificial.**

En 2023, investigadores de la Universidad de Sogang y el Instituto de Tecnología de Harbin identificaron los [componentes más prometedores y los mayores desafíos de las mitocondrias y cloroplastos artificiales](https://www.eurekalert.org/news-releases/983815), Shin Kwanwoo (2023), junto a Hyun Park, Weichen Wang, Seo Hyeon Min, Yongshuo Ren y Xiaojun Han publicaron "[Artificial organelles for sustainable chemical energy conversion and production in artificial cells: Artificial mitochondrion and chloroplasts](https://pubs.aip.org/aip/bpr/article-abstract/4/1/011311/2879146/Artificial-organelles-for-sustainable-chemical?redirectedFrom=fulltext)"

Si los científicos pueden crear mitocondrias y cloroplastos artificiales, podríamos potencialmente desarrollar células sintéticas que puedan generar energía y sintetizar moléculas de manera autónoma. Esto abriría el camino para la creación de organismos o biomateriales completamente nuevos.

Un año después, científicos lograron replicar un sistema de conversión de energía que utiliza solo cinco componentes, en lugar de los cientos presentes en las mitocondrias naturales. Esto demuestra que es posible simplificar drásticamente el sistema manteniendo su función esencial.

**Implementación en un sustrato digital.**

Si el ser es originalmente digital (hipótesis del universo como simulación), la mitocondria se "reconstruiría" no copiando su estructura biológica, sino reimplementando su función en lenguaje fundamental del sistema (bits, qubits u otro). Esto es análogo a cómo [Eon Systems PBC](https://www.linkedin.com/preload/?_bprMode=vanilla#) no programó el comportamiento de la mosca, sino que permitió que emergiera de la estructura del conectoma. De manera similar, una "mitocondria digital" no sería un código que calcula ATP, sino un algoritmo que procesa información de entrada y genera información de salida según reglas que emulan las leyes de la termodinámica.

Como siempre, debemos anticiparnos a:

### **Conflictos y soluciones técnicas.**

...porque ese es el trabajo.

Complejidad computacional (un clásico entre estos artículos).

* Escala de simulación. El problema es que una célula contiene cientos (miles) de mitocondrias, cada una con sus propias dinámicas. Ya vimos que pueden emular sus funciones con solo 5 componentes elementales; aún así, está la Simulación multiescala: [Modelos coarse-grained](https://en.wikipedia.org/wiki/Coarse-grained_modeling) para poblaciones de mitocondrias, modelos detallados solo para un subconjunto representativo.  
* Tiempo real. Las reacciones enzimáticas ocurren en escalas de microsegundos a milisegundos. ¿Solución? Integradores adaptativos que ajustan el paso de tiempo según la actividad del sistema.  
* Estocasticidad, que son eventos como la apertura de poros de transición de permeabilidad son probabilísticos y raros. El [Algoritmo de Gillespie](https://en.wikipedia.org/wiki/Gillespie_algorithm) acelerado con detección de eventos raros mediante técnicas de splitting.

[Eric Arkfel, Zichen Wan, Hiroyuki Hakozak, Johannes Schöneberg](https://sciety.org/articles/activity/10.1101/2025.04.09.647865) (2025):

Usando datos de imágenes de células Cal27, construimos gemelos digitales que incorporan redes mitocondriales, redes de microtúbulos, motores dineína y quinesina, la membrana plasmática y el núcleo. La dinámica mitocondrial difusiva pasiva se parametriza utilizando simulaciones estocásticas de reacción-difusión en ReaDDy

**Precisión de datos de entrada. Enumeremos sus conflictos y posibles soluciones.**

* Variabilidad entre tejidos. El control de la producción de ATP mitocondrial presenta [patrones diferentes según el tejido u órgano](https://yeastgenome.org/reference/S000141447). No somos totalmente rígidos ni tampoco enteramente blandos. La solución son los modelos parametrizables por tejido. Una arquitectura modular permite cargar diferentes conjuntos de parámetros según el tipo celular.  
* Falta o ausencia de datos cinéticos. Muchas constantes enzimáticas no han sido medidas experimentalmente, y hay aún por descubrirse. Aquí el Aprendizaje Automático puede ser la solución al inferir parámetros a partir de datos fisiológicos microscópicos (consumo de oxígeno, producción de lactato...).

**Integración con el Cerebro Digital.**

El conflicto más relevante en el contexto de Eon Systems PBC es cómo integrar la simulación mitocondrial con la emulación neuronal. La actividad neuronal consume aproximadamente el 20% del ATP total del cuerpo, y las neuronas dependen críticamente del transporte mitocondrial a lo largo de los axones.

El tráfico neuronal, en particular el transporte mitocondrial, es esencial para mantener la función axonal y la integridad neuronal, estando las alteraciones patológicas estrechamente vinculadas a las enfermedades neurodegenerativas.

[(Communications Biology, 2025).](https://www.nature.com/articles/s42003-025-08728-y)

Solución: implementar un bucle de retroalimentación bidireccional, es decir:

* Las neuronas digitales consumen ATP de un "pool energético" virtual.  
* El consumo de ATP activa la producción mitocondrial en las regiones de alta demanda.  
* Las señales de calcio (modeladas como spikes adicionales) modula la actividad mitocondrial.

### **Final cinematográfico: la energía de la Conciencia Digital.**

Sé que te estaré pidiendo más de lo que me has dado en todo este tiempo, pero seguramente te habrás preguntado, ¿y cómo podría ser esto con las otras películas-series mencionadas ya en los artículos de hace una semana? Veamos. La reinterpretación digital de la mitocondria encuentra eco en varias obras de ciencia "ficción" que exploran la relación entre energía y conciencia artificial:

* **The Matrix (1999)**, plantea la idea distorsionada de que los humanos son utilizados como "baterías". Aunque biológicamente inexacta (el cuerpo humano produce más calor que electricidad), la premisa subyacente (aquella de que la conciencia requiere energía), es correcta. Una mente digital necesitaría una fuente de energía equivalente al ATP.  
* **Transcendence (2014)**. El Dr. Will Caster, tras subir su conciencia a una red de supercomputadoras, debe gestionar las ingentes demandas energéticas de su nueva existencia. La película sugiere que una conciencia digital requiere infraestructura física para mantenerse, una idea que conecta directamente con la necesidad de simular procesos metabólicos como los mitocondriales. Ya luego vimos en qué se convirtió. Un clásico obligatorio.  
* **Ghost in the Shell (1995)**. La Mayor Motoko Kusanagi, una cyborg con un cerebro humano preservado, depende de fuentes de energía externas para mantener su "cáscara". La serie explora la idea de que incluso una conciencia parcialmente digital está anclada a necesidades energéticas biológicas o sintéticas. Extraordinarias ilustraciones, por cierto.  
* **Pantheon (2022-2023)**: Los "Uploaded Intelligences" (UIs) alojados en la nube requieren enormes centros de datos con refrigeración avanzada, una representación de la "mitocondria digital" a escala de infraestructura.

Cuando quieras, conversamos sobre esto. Luego de este maratón triple, no creo que no requieras un profesional de la psicología, sino un nutriólogo, un químico o un biólogo. Aunque esté en formación, puedo darte luces al respecto. Continuemos con el IV capítulo.

***Prof. Jesús Mateus**, matemática e ingeniería Data & AI VR.*

Referencias:

[Aimar-Beurton M, et al. (2002) | SGD](https://yeastgenome.org/reference/S000141447)

[Científicos lograron simular con IA un ciclo celular completo y recrearon por computadora su evolución \- Infobae](https://www.infobae.com/america/ciencia-america/2026/03/13/cientificos-crearon-la-primera-celula-digital-simulada-molecula-a-molecula/)

[Instituto Nacional de Bioingenieria e Imagenes Biomedicas Modelado Computacional](https://www.nibib.nih.gov/sites/default/files/Modelado%20Computacional.pdf)

[SACBS-tema-5-FAS-trans.pdf](https://www.cs.us.es/~marper/docencia/SACBS/2017-2018/temas/SACBS-tema-5-FAS-trans.pdf)

[Desarrollo de un simulador de la bioenergética del ejercicio](https://repositorioinstitucional.buap.mx/items/bfa92912-d74b-4af7-8d71-33a07c2b63fc)

[Virtual Cell Based Assay simulations of intra-mitochondrial concentrations in hepatocytes and cardiomyocytes \- ScienceDirect](https://www.sciencedirect.com/science/article/pii/S0887233317302618)

[Virtual Cell Based Assay simulations of intra-mitochondrial concentrations in hepatocytes and cardiomyocytes | Article Information | J-GLOBAL](https://jglobal.jst.go.jp/en/detail?JGLOBAL_ID=201702229802759115)

[S-EPMC5745147 \- Virtual Cell Based Assay simulations of intra-mitochondrial concentrations in hepatocytes and cardiomyocytes. \- OmicsDI](https://www.omicsdi.org/dataset/biostudies-literature/S-EPMC5745147)

[Computational Modeling of Mitochondrial Energy Transduction \- PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC4051289/)

[Vista de Modelo simplificado de la mitocondria como un sistema de multicapas finitas y periódicas | Revista Politécnica](https://revistas.elpoli.edu.co/index.php/pol/article/view/880/1481)

[Smart Mitochondrial Assay LIVE](https://www.nanolive.com/products/live-cell-analytics/smart-mitochondrial-assay-live-ga/)

[Second colloque du GDR BioSynSys \-](https://biosynsys2016.sciencesconf.org/browse/author31ab.html?authorid=410645) [Sciencesconf.org](http://sciencesconf.org/)

[LifeBrush: Painting, simulating, and visualizing dense biomolecular environments \- ScienceDirect](https://www.sciencedirect.com/science/article/abs/pii/S0097849319300615)

[Energy in Motion: Illuminating the Elusive Movements of Mitochondrial Networks](https://escholarship.org/uc/item/63t9h5jp)

[Mitochondrio \- a Unity platform-based simulation of mitochondrial network dynamics | Physiology | American Physiological Society](https://journals.physiology.org/doi/abs/10.1152/physiol.2025.40.S1.0583)

[Author: Stuart, Jeffrey : Search](https://journals.physiology.org/authored-by/Stuart/Jeffrey)

[Author: Wiebe, Ben : Search](https://journals.physiology.org/authored-by/Wiebe/Ben)

[Author: Vega Jimenez, Rodrigo : Search](https://journals.physiology.org/authored-by/Vega+Jimenez/Rodrigo)

[How to Draw Four Dimensional Figures \- HubPages](https://discover.hubpages.com/art/How-to-Draw-Four-Dimensional-Figures)

[Whole-cell particle-based digital twin simulations from 4D lattice light-sheet microscopy data | Sciety](https://sciety.org/articles/activity/10.1101/2025.04.09.647865)

[Whole-cell particle-based digital twin simulations from 4D lattice light-sheet microscopy data](https://www.biorxiv.org/content/10.1101/2025.04.09.647865v1.full.pdf)

[In silico reconstructions underpin aberrant trafficking dynamics in deficient axons of Dst knockout and Dst/Nefl double-knockout mice | Communications Biology](https://www.nature.com/articles/s42003-025-08728-y)

[Virtual Cell Based Assay simulations of intra-mitochondrial concentrations in hepatocytes and cardiomyocytes \- PubMed](https://pubmed.ncbi.nlm.nih.gov/28911986/)

[Worth AP \- Search Results \- PubMed](https://pubmed.ncbi.nlm.nih.gov/?term=Worth+AP&cauthor_id=28911986)

[Louisse J \- Search Results \- PubMed](https://pubmed.ncbi.nlm.nih.gov/?term=Louisse+J&cauthor_id=28911986)

[Macko P \- Search Results \- PubMed](https://pubmed.ncbi.nlm.nih.gov/?term=Macko+P&cauthor_id=28911986)

[Sala Benito JV \- Search Results \- PubMed](https://pubmed.ncbi.nlm.nih.gov/?term=Sala+Benito+JV&cauthor_id=28911986)

[Paini A \- Search Results \- PubMed](https://pubmed.ncbi.nlm.nih.gov/?term=Paini+A&cauthor_id=28911986)

[The powerhouse of the future: Artificial cells | EurekAlert\!](https://www.eurekalert.org/news-releases/983815)

[Artificial organelles for sustainable chemical energy conversion and production in artificial cells: Artificial mitochondrion and chloroplasts | Biophysics Reviews | AIP Publishing](https://pubs.aip.org/aip/bpr/article-abstract/4/1/011311/2879146/Artificial-organelles-for-sustainable-chemical?redirectedFrom=fulltext)

[Synthetic mitochondria as therapeutics against systemic aging: a hypothesis \- PubMed](https://pubmed.ncbi.nlm.nih.gov/25182226/)

[Coarse-grained modeling \- Wikipedia](https://en.wikipedia.org/wiki/Coarse-grained_modeling)

[Gillespie algorithm \- Wikipedia](https://en.wikipedia.org/wiki/Gillespie_algorithm)

[Aimar-Beurton M, et al. (2002) | SGD](https://yeastgenome.org/reference/S000141447)