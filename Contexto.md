## **Problemática**
Hoy en día, la gestión de residuos en lugares públicos plantea serios desafíos que van más allá de la simple recogida y eliminación de residuos. En muchas áreas urbanas y espacios concurridos, la acumulación de desechos se ha convertido en un problema crítico que afecta no solo la estética de los lugares, sino también la salud pública y los impactos ambientales. La recogida manual tradicional no sólo es ineficiente, sino que también implica una distribución desigual de los recursos humanos, ya que algunos contenedores pueden llenarse más rápido que otros.

Este escenario crea una necesidad urgente de una solución innovadora para gestionar los residuos de manera eficiente, sostenible y tecnológica. La falta de sistemas automatizados de recogida y eliminación de residuos contribuye a la contaminación ambiental y la congestión en los lugares públicos.

En este contexto surge la propuesta de desarrollar un contenedor de residuos automático con tecnología ESP32, capaz de detectar con precisión el nivel de llenado y activar automáticamente la apertura del contenedor de residuos. Este enfoque tiene como objetivo optimizar la recolección de basura priorizando la asignación de recursos en función de la demanda real en cada contenedor. Además, la adopción de esta tecnología no sólo mejorará la eficiencia operativa sino que también reducirá el impacto de los residuos al aire libre, reduciendo así la contaminación ambiental.

## **Objetivo General**

Desarrollar e implementar un sistema automatizado de gestión de residuos mediante un contenedor de basura con tecnología ESP32 que optimice la recolección de residuos en áreas públicas, aumentando la eficiencia operativa y ayudando a reducir la contaminación ambiental.

## **Objetivos específicos**

* Diseñar y crear un prototipo de un bote de basura automático que pueda detectar con precisión su nivel de llenado mediante sensores integrados.

* Programe el sistema utilizando Thonny IDE con MicroPython, asegurándose de que el ESP32, los sensores y el actuador (servomotor) interactúen correctamente.

* Implemente un algoritmo de control que le permita abrir automáticamente el bote de basura cuando se detecte un nivel de llenado crítico, facilitando la recolección de residuos.

* Comprobar el funcionamiento del sistema en entornos de prueba que simulen condiciones de uso de la vida real, ajustando parámetros si es necesario.

* Evalúe el rendimiento de un contenedor de reciclaje automático en comparación con los métodos de recolección tradicionales midiendo la frecuencia de recolección requerida y el rendimiento de la gestión de contenedores.

* Analizar el impacto ambiental del sistema reduciendo la exposición a residuos al aire libre y minimizando la contaminación en áreas públicas.

## ** Alcance**

Como parte de la mejora de la gestión de residuos en entornos públicos, este proyecto tiene como objetivo desarrollar un bote de basura automático integrando la tecnología ESP32. El alcance cubre varios aspectos desde el diseño hasta la validación del prototipo, pero con ciertas limitaciones y exclusiones.

* Inclusión:

El objetivo del diseño del prototipo es crear una estructura física funcional que albergue un sensor ultrasónico para medir con precisión el nivel de relleno del vertedero. Se instala un servomotor para abrir la tapa de forma controlada, lo que permite recoger los residuos de forma eficiente. Programar el ESP32 a través del entorno Thonny IDE con MicroPython es crucial para la correcta interacción entre los componentes del sistema.

El desarrollo también prevé la implementación de un algoritmo de control inteligente. Este algoritmo se encarga de activar la apertura automática del cubo de basura cuando se detecta un nivel de llenado crítico. El objetivo es optimizar la eficiencia de la recogida de residuos y adaptar la respuesta del sistema a las necesidades reales de cada contenedor.

La validación del prototipo se realiza en entornos de prueba simulados, intentando emular condiciones operativas reales para evaluar la efectividad y confiabilidad del sistema.

* Exclusión:

En el marco de este proyecto no está prevista la producción a gran escala del vertedero automático. La atención se centra en la creación de un prototipo funcional que demuestre la viabilidad del concepto.

La integración total en la infraestructura urbana existente, como los sistemas de gestión de residuos municipales, no formará parte del proyecto. El objetivo es validar la eficiencia del sistema a nivel de prototipo antes de considerar integraciones más amplias.

Asimismo, el proyecto no optimizará el sistema para gestionar específicamente diferentes tipos de residuos. Aunque el prototipo está diseñado para la gestión de residuos en general, no está especializado para la clasificación de distintos tipos de residuos (plástico, papel, etc.).

* Restricciones:

El desarrollo se realiza utilizando los recursos técnicos disponibles, incluidos sensores y componentes estándar en el mercado.


Se establece un límite presupuestario para la adquisición de materiales y componentes para garantizar una implementación económica y sostenible.

## Cronograma

El desarrollo del basurero automático sigue una hoja de ruta detallada que se extiende desde la fase de diseño inicial hasta la implementación y evaluación del prototipo. A continuación se muestra un cronograma tentativo para guiar el progreso del proyecto:

* Semanas 1-2: Diseño y Requerimientos

Identificación de requisitos y dimensiones del basurero.
Creación de esquemas y modelos conceptuales.

* Semanas 3-4: Adquisición de Materiales

Selección y compra de componentes necesarios.
Establecimiento de un presupuesto.

* Semanas 5-6: Desarrollo del Código y Configuración

Configuración de Thonny IDE con MicroPython.
Programación del ESP32 para la interacción entre componentes.

* Semanas 7-8: Integración de Componentes

Ensamblaje del prototipo y verificación de conexiones.

* Semanas 9-10: Implementación del Algoritmo y Pruebas

Desarrollo del algoritmo de control.
Pruebas de funcionamiento y ajustes según los resultados.

* Semanas 11-12: Validación en Entornos de Prueba

Simulación de condiciones reales y ajustes finales.

* Semanas 13-14: Documentación y Presentación

Elaboración de documentación detallada.
Preparación de presentación de resultados.

* Semana 15: Evaluación y Retroalimentación

Evaluación del prototipo y recopilación de retroalimentación.
