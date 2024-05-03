# Observaciones sobre Escenarios de Prueba

En esta sección se detallan las observaciones y notas importantes sobre los escenarios de prueba realizados.

## Cantidad de Escenarios

Debido a la separación del grupo de trabajo, se ajustó la cantidad de escenarios proporcionales a dos personas.

## Observaciones Específicas

### Escenario de Prueba Flaky - Crear Draft

Se observó que el escenario de prueba para crear un borrador es un poco flaky. Esto se debe a que dos componentes visuales tienen el mismo nombre y la misma configuración, lo que confunde la prueba automatizada.

### Problemas con la Barra de Búsqueda

Durante la prueba del escenario de búsqueda, se identificó que la barra de búsqueda no funcionaba correctamente. Esto afectó la capacidad de encontrar la publicación creada durante la prueba.

### Dificultades en la Visualización del View Site

En el escenario de prueba para visualizar el sitio, no fue posible encontrar ningún elemento desplegado dentro del View Site. Esto sugiere un problema potencial con la renderización o disponibilidad de los elementos en el entorno de prueba.

## Notas Finales

A pesar de las observaciones mencionadas anteriormente, se espera que todos los demás escenarios de prueba funcionen correctamente. Se recomienda abordar las áreas identificadas para mejorar la estabilidad y confiabilidad de las pruebas automatizadas.

