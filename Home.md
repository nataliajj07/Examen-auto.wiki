Presenta un documento escrito completo alojado en una Wiki en línea, donde se evidencia coherencia y claridad en su contenido. Considera todos los requerimientos establecidos. Las tablas y figuras son estéticamente armónicas, se hace un uso racional de ellas. La presentación de citas y referencias bibliográficas es la adecuada según normas IEEE. 
Además de lo anterior, presenta un documento bien escrito (sin errores ortográficos), es fácil de leer y la narrativa es interesante.

Elaborar una documentación de las etapas de diseño, desarrollo e implementación del proceso automatizado. Incluir también el diagrama de circuito eléctrico (i.e., conexión sensores, actuadores al PLC), definición de variables (nombre, atributo [entrada, salida, relay interno, tiempo, contador], tipo, descripción), diagrama de actividades o secuencia del proceso automatizado y programación Ladder debidamente documentados.

## Integrantes
1. Andrés Julián Avella Cortés - 0000202312
2. Natalia Jiménez Julio - 0000198007
3. Nicolás Andrés Suárez Cocunubo - 0000204606
## Planteamiento del problema
La empresa Fruver S.A. cosecha mandarinas para comercializarlas a nivel nacional. Para el año 2023, la empresa se propuso aumentar su producción y competir en el mercado internacional. Para esto, la Junta Directiva ha separado un rubro en el presupuesto, con el fin de empezar a automatizar su proceso de producción, de manera particular, su línea de empaquetamiento. La línea opera como sigue: unos operarios reciben contenedores con las cosechas. Seguido, los operarios colocan las mandarinas con calidad de exportación (sin manchas, grandes) sobre una primera banda transportadora. Otros operarios recogen las mandarinas de la primera banda y las empacan dentro de cajas, de a 50 mandarinas cada una. Las cajas (vacías) están dispuestas sobre una segunda banda transportadora, activada de forma manual por un operario a medida que se van llenando las cajas, para su posterior alistamiento y despacho. Las mandarinas que no son de exportación, pasan por un proceso similar para el consumo local. Con la automatización, se busca aumentar la producción con calidad de exportación a 100 cajas diarias.
## Requerimientos
1. Automatizar el proceso utilizando PLC, sensores y actuadores.
2. La automatización debe permitir a un operador iniciar el proceso y pararlo en caso de emergencia desde una interfaz HMI (Human Machine Interface) y por medio de interruptores físicos. Adicionalmente, se debe indicar que el proceso está en funcionamiento a través de indicadores de luz piloto.
3. El HMI debe proporcionar en tiempo real los estados de cada etapa del proceso (por medio de “animaciones”), de sensores y actuadores (por medio de indicadores luminosos), i.e., un HMI que simule claramente la dinámica del proceso automatizado. El HMI se debe desarrollar en Codesys. La programación se debe realizar en lenguaje Ladder y empleando una aproximación de proceso controlado por tiempo.
4. Por medio de un prototipo funcional (equipos y componentes reales), se debe demostrar al Gerente de la empresa las funcionalidades de la automatización diseñada y desarrollada para el proceso descrito. Para el montaje físico del prototipo, utilice plataformas que soporten OpenPLC, el cual correrá la lógica Ladder desarrollada en OpenPLC, que lee los sensores reales y maneja los actuadores reales considerados en el diseño (e.g., motores, sensores de proximidad, indicadores luminosos) para ejecutar la automatización del proceso, empleando una aproximación de proceso controlado por sensores.

























