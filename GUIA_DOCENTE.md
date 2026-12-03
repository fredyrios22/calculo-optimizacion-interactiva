# Guía docente — Sesión 15: Optimización y modelación

**Autor:** John Fredy Ríos Restrepo.

**Público:** estudiantes de primer semestre de Ingeniería en Cálculo Diferencial.  
**Duración:** 90 minutos de clase; el trabajo independiente no está incluido.

## Objetivos de aprendizaje
1. Identificar variables, restricciones y función objetivo.
2. Construir y analizar el dominio admisible.
3. Calcular puntos críticos y justificar extremos absolutos.
4. Explicar por qué una exploración numérica no equivale a una demostración.

## Secuencia de clase
| Etapa | Tiempo | Preguntas e intervenciones |
|---|---:|---|
| Inicio | 10 min | ¿Una caja más alta siempre tiene mayor volumen? Recoger predicciones antes de mostrar el simulador. |
| Simulador | 15 min | Variar x, observar base y volumen. ¿Qué pasa cerca de los límites? Pedir registrar conjetura. |
| Modelo | 15 min | ¿Por qué cada lado de la base pierde 2x? ¿Qué significa x=15? |
| Derivadas | 20 min | Resolver V'=0; discriminar soluciones admisibles; estudiar signos de V' para probar máximo absoluto. |
| Práctica | 15 min | Ejemplo del cercado; actividades con soluciones ocultas. |
| Evaluación | 10 min | Dos retos con criterios publicados en la web. Pedir argumentos, no solo resultados. |
| Cierre | 5 min | Sintetizar modelación y asignar trabajo independiente. |

## Fundamento matemático
Para una lámina de 30×30 cm: V(x)=x(30−2x)², 0<x<15. V'(x)=12(x−5)(x−15). V' positiva en (0,5) y negativa en (5,15). Máximo absoluto: V(5)=2000 cm³, caja de 20×20×5 cm. No existe mínimo absoluto en el dominio abierto; ínfimo 0.

## Dificultades anticipadas
- Confundir aumento de altura con aumento de volumen: comparar recortes x=2, 5, 10.
- Considerar x=15 solución física porque V'(15)=0: exigir dominio y explicación geométrica.
- Inferir máximo absoluto únicamente de V''(5)<0: distinguir criterio local de argumento global por monotonía.

## Verificación del simulador
El control restringe x a [0.1,14.9] con pasos de 0.1 cm para evitar cajas degeneradas. La función matemática admite todo 0<x<15; el deslizador muestra un subconjunto. Las dimensiones y el volumen se calculan directamente con x, 30−2x y x(30−2x)². La gráfica SVG representa esa función sobre [0,15] solo como referencia visual, incluyendo los valores límite de volumen 0 en extremos que **no pertenecen** al dominio físico.

## Trabajo independiente
Lámina rectangular de 30×20 cm: V=x(30−2x)(20−2x), 0<x<10. Derivada V'=12x²−200x+600. Solución óptima α=(25−5√7)/3 cm. La otra raíz β=(25+5√7)/3 es mayor que 10. V′=12(x−α)(x−β) es positiva en (0,α) y negativa en (α,10), lo que prueba el máximo absoluto. El ejemplo de la caja introduce la modelación; el cercado transfiere el método a una restricción lineal; la actividad 1 practica la transferencia y la actividad 2 refuta una generalización incorrecta.

## Entrega
Abrir index.html en un navegador moderno, sin instalación. Comprobar la versión actualizada en el alojamiento web estático ya publicado, los permisos, los botones, los cálculos y la visualización en móvil. Consultar la bibliografía de referencia verificada y la declaración de IA adjunta. No se deben inventar referencias ni fechas.

## Transparencia de IA
Se utilizó ChatGPT (OpenAI, GPT-6) como apoyo para redactar el prototipo, la guía y las explicaciones en noviembre de 2026. El autor revisó el prototipo visualmente y tomó decisiones sobre el recorrido didáctico. Antes de entregar, consultar DECLARACION_IA.md (plan ChatGPT Plus confirmado) y documentar la verificación integral efectivamente realizada. La referencia del curso se verificó mediante portada y créditos editoriales.


## Bibliografía de referencia del curso

Smith, R. T., Minton, R. B., & Rafhi, Z. A. T. (2019). *Cálculo: trascendentes tempranas* (J. E. Murrieta Murrieta & A. E. García Hernández, Trads.; 5.ª ed.). McGraw-Hill/Interamericana Editores. (Trabajo original publicado en 2018).

ISBN 978-1-4562-6987-6. Acceso: https://www.ebooks7-24.com/?il=9166. Datos verificados mediante portada y créditos editoriales aportados por el autor. No se atribuyen ejercicios a páginas específicas no verificadas.


## Actualización v1.1 — 2 de diciembre de 2026
El simulador inicia en x=3, sincroniza el desarrollo plano, la proyección isométrica de la caja abierta, las dimensiones y la gráfica con extremos abiertos. Se añadió diagnóstico inicial y fundamentación de extremos, Fermat, valor extremo y criterios de derivadas.

| Etapa | Intención didáctica | Evidencia esperada |
|---|---|---|
| Inicio | Activar conocimientos previos | Predicción y respuestas diagnósticas |
| Simulador | Coordinar representaciones y conjeturar | Registro de dimensiones y volúmenes |
| Modelo | Traducir restricciones geométricas | Función objetivo y dominio justificado |
| Derivadas | Diferenciar conjetura y demostración | Argumento de monotonía y máximo absoluto |
| Práctica | Transferir y refutar generalizaciones | Soluciones y contraejemplo |
| Evaluación | Valorar comprensión conceptual | Argumentos sobre dominio y prueba global |
| Cierre | Sistematizar y transferir | Modelo de lámina rectangular |

El docente solicita predicciones antes de revelar soluciones y orienta la comparación de representaciones. Los tiempos originales se conservan; su suficiencia deberá comprobarse en una implementación real. La prueba en navegador de la versión v1.1 sigue pendiente.

## Actualización v1.2 — 2 de diciembre de 2026
En la etapa 2 se añade un control de plegado de 0° a 90°, con reproducción y detención, y una tangente dinámica opcional con pendiente V′(x)=12(x−5)(x−15) en cm². El volumen mostrado corresponde a la caja final, no a una configuración parcialmente plegada. Pedir al estudiante comparar el signo de V′ antes y después de x=5 y explicar la tangente horizontal. Se conservan los 90 minutos. El autor confirmó las ocho comprobaciones funcionales de v1.1; v1.2 requiere una nueva prueba en navegador.

## Actualización v1.3 — 2 de diciembre de 2026
El autor confirmó la validación funcional de v1.2. Se incorporó MathML nativo en tres ecuaciones principales para mantener independencia de bibliotecas externas, pistas progresivas, una pregunta de dominio con retroalimentación diferenciada, guardado local de respuestas escritas y ajustes de diseño adaptable. Las respuestas no se transmiten al docente; pueden borrarse desde la página. Pedir al estudiante intentar cada actividad antes de abrir pistas o soluciones. Se mantienen los tiempos de clase; falta comprobar su suficiencia en una aplicación real y validar v1.3 en navegador, móvil y tecnologías de asistencia.

## Actualización v1.4 — 2 de diciembre de 2026
El autor confirmó la revisión de v1.3 y solicitó visualizar simultáneamente lámina, caja y gráfica. Se reorganizó el laboratorio en tres paneles sincronizados en escritorio, con controles comunes, vista ampliada y adaptación a pantallas estrechas. Se preservan los cálculos y las actividades. La comprobación de la distribución en navegadores y resoluciones reales sigue pendiente.

## Estado final — v2.0.1 (2 de diciembre de 2026, Colombia)
El autor confirmó las siete comprobaciones de v2.0: versión pública, bibliografía, acceso privado, laboratorio, visualización en teléfono, cinco archivos en ZIP y apertura local sin conexión. No se realizó una auditoría exhaustiva de accesibilidad ni de todos los navegadores.
La revisión editorial v2.0.1 reorganiza las pistas y completa la prueba del ejercicio independiente, sin cambiar el código del simulador. Los apartados de versiones anteriores son históricos. Descargar nuevamente el ZIP y comprobar la edición publicada antes de subir a Moodle.
