# Guía del instructor: ejercicios paso a paso

Cada ejercicio sigue el mismo ritmo de cinco pasos, y esta guía te da el guion de cada uno con las diapositivas y los archivos del repo de alumnos. Complementa a la [guía por bloques](guia-instructor.md).

## Cómo usar esta guía

1. **Presenta** el ejercicio con su diapositiva (2 min): objetivo, tiempo y qué se entrega.
2. **Demuestra** en vivo lo mínimo necesario (3 a 5 min).
3. **Que arranquen.** Les indicas el `README.md` de su carpeta en `ejercicios/`.
4. **Circula** con las señales de alerta de cada ejercicio.
5. **Cierra** (3 min) con la pregunta final, para que cada alumno diga qué hizo Copilot que no esperaba.

| Ejercicio | Diapositivas | Carpeta de alumnos | Tiempo |
| --- | --- | --- | --- |
| 0. Verificar el entorno | Antes del curso | `ejercicios/ej0-verificar-entorno/` | 10 min |
| 1. Autocompletado | 15, 16 y 17 | `ejercicios/ej1-autocompletado/` | 30 + 50 min |
| 2. Chat, instrucciones y skill | 18 a 28 | `ejercicios/ej2-chat-contexto-prompting/` y `.github/` | 30 min |
| 3. Código legacy | 29 a 31 | `ejercicios/ej3-codigo-legacy/` | 30 min |
| 4. Descuentos con el agente | 32 a 36 | `src/` | 55 min |
| 5. Mockup a React | 37 | `web/` | 30 min |
| Opcional: revisar un PR | 39 a 41 | `ejercicios/ej-opcional-revision-pr/` | 20 min |

**Regla para todos:** commit al terminar cada ejercicio (`git add -A && git commit -m "Ejercicio N"`) y trabajar en la rama `main` de su propia copia, nunca en el repo del instructor.

## Ejercicio 0: verificar el entorno (10 min)

El objetivo es descubrir los problemas de entorno antes del autocompletado, porque después todos van a ritmos distintos. Idealmente se hace antes del curso; si no, es lo primero del día.

**Antes de empezar:** confirma que la plantilla es pública o que todos tienen acceso, y que cada alumno ya tiene su copia (*Use this template*).

0. Crear su repositorio a través del template: https://github.com/MariluRomero13/copilot-curso-alumnos
1. Pide que abran su copia VS Code.
2. Que ejecuten `npm install` y `npm test`. Deben ver **3 pruebas pasando**.
3. Que ejecuten `npm start` y abran `http://localhost:5000/products`. Después `Ctrl+C`.
4. **Comprobación de Copilot,** en este orden:
    - Escribir un comentario en un archivo y ver el texto gris (ghost text).
    - Abrir el chat (`Ctrl+Alt+I`) y confirmar que ven el selector de agentes (Agent, Plan, Ask).
    - Ejecutar *Chat: Open Customizations* desde la paleta (`Ctrl+Shift+P`).
5. Primer commit de control: `git commit --allow-empty -m "Entorno verificado"`.

**Señales de alerta**

- Node.js menor a 20 o instalación sin terminar: el alumno no pasará `npm test`.
- No ven el selector de agentes: versión antigua de VS Code o distinto destino de sesión. Pide que actualicen o revisa el selector del chat.
- Licencia inactiva: se nota porque no hay ghost text ni respuesta en el chat.

**Cierre:** pide que levanten la mano quienes **no** terminaron los cinco pasos y resuélvelo antes de seguir.

## Ejercicio 1: autocompletado (30 + 50 min)

**Diapositivas:** 15 (tres técnicas), 16 (cuatro teclas) y 17 (el ejercicio). **Regla del ejercicio:** nada de chat, solo autocompletado, comentarios y NES.

**Antes de empezar (5 min)**

1. Muestra las cuatro teclas de la diapositiva 19: `Tab`, `Esc`, `Alt + ]` y `Ctrl + Der.` En teclados en español `Alt + ]` suele chocar, así que pide que lo reasignen si no responde.
2. Abre `tramoA_ghostText.js` y haz una demo: borra el cuerpo de una función y deja que Copilot la complete.

**Tramo A: ghost text (10 min)** · `tramoA_ghostText.js`

1. Que borren el cuerpo de cada función y escriban solo la firma. Juntar las llaves, dar CRTL + Enter y ver que sugerencia hace copilot.
2. Que practiquen aceptar, descartar, alternar y aceptar palabra por palabra.
3. En `esEmailValido`, que prueben `a@b`, `a@@b.com` y un correo vacío. La idea es que una sugerencia puede verse bien y estar mal.
    * En la terminal abrir cd ejercicios/ej1-autocompletado, node -i,
    * Cargar: const { esEmailValido } = require('./tramoA_ghostText');
    * Probar la función con: esEmailValido('a@@b.com');
    * Para salir con CRTL+C
4. Entregable: las 4 funciones y una nota con **una sugerencia que rechazaron** y por qué.

**Tramo B: por comentarios (10 min)** · `tramoB_comentarios.js`

1. Bajo cada comentario escriben la firma y dejan que Copilot complete.
2. Si no es lo esperado, **mejoran el comentario, no el código.**
3. Prueban con `PRODUCTOS` en `node -i`. Entregable: 4 funciones y cuántos comentarios reescribieron.

**Tramo C: Next Edit Suggestions (10 min)** · `tramoC_nes.js`

1. Confirman que `github.copilot.nextEditSuggestions.enabled` está activo.
2. En `crearProducto` cambian `nombre` por `nombreComercial` y siguen las sugerencias con `Tab`, revisando cada una.
3. Ojo con la desestructuración `({ nombre })` y con los accesos `p.nombre`. Al final buscan con `Ctrl+F` si quedó alguna referencia a `nombre`.

**Ejercicio completo: inventario (50 min)** · `inventario.js`

1. Escriben un comentario JSDoc de la clase y construyen `Inventario` con `agregar`, `eliminar`, `buscar`, `stockBajo`, `proximosACaducar` y `reporte`, exportada con `module.exports = { Inventario }`.
2. Validan con `npm run test:ej -- ej1`. Deben pasar las 8 pruebas de `inventario.test.js`, que **no se modifican.**
3. Criterios: JSDoc en todos los métodos, sin chat y capaces de explicar cada línea.
4. Para quien termina antes: `actualizarStock(sku, delta)` sin permitir stock negativo, con dos pruebas escritas a mano.

**Señales de alerta**

- Alguien abre el chat: recuérdales la regla, porque el objetivo es sentir cómo el contexto mejora el ghost text.
- `proximosACaducar` con fechas: es el método más delicado: incluye productos ya caducados y el orden de urgencia, así que conviene revisarlo con las pruebas.
- Aceptan todo con `Tab` sin leer: haz que expliquen en voz alta una función elegida al azar.

**Cierre (3 min):** ¿qué sugerencia rechazaron y qué les hizo dudar de ella?

## Ejercicio 2: chat, instrucciones y skill (30 min)

**Antes de este ejercicio** das los módulos de chat, contexto y prompting con las diapositivas 18 a 28. **Para este ejercicio:** diapositiva 32. Archivos: `ejercicios/ej2-chat-contexto-prompting/utilidades.js` y `src/app.js`.

**Demo previa (5 min, dentro del bloque 4)**

1. Crea `.github/copilot-instructions.md` con la regla "Empieza cada respuesta con *Hola equipo*".
2. Abre un chat **nuevo**, ejecuta *Chat: Open Customizations* y muestra que la regla aparece. Haz una pregunta y revisa *References* en la respuesta.
3. Borra la regla de prueba. Esa verificación es lo que ellos repetirán con sus reglas reales.

**Parte 1: chat, comandos y modelos (8 min)** · `utilidades.js` tiene cuatro funciones `f1` a `f4` con nombres crípticos y `var`.

1. `f1` con inline chat (`Ctrl+I`): renombrar con nombres descriptivos, usar `const` y `let` y agregar JSDoc.
2. `f2` con inline chat: pedir JSDoc en español con parámetros, retorno y un ejemplo. Si no aparece, la instrucción debe ser explícita.
3. `f3`: pedir que explique la función. El promedio móvil falla en los últimos elementos: que **pidan la causa antes de aceptar el arreglo.**
4. `f4`: ¿Qué hace esta función y qué pasa si pct es mayor que 100 o negativo?
5. Con el agente **Ask**, la misma pregunta con dos modelos (uno específico y **Auto**) y anotar cuál respondió mejor y por qué.

**Parte 2: contexto e instrucciones (10 min)**

1. Adjuntan `src/app.js` (Add Context o arrastrando) y preguntan qué validaciones faltan en `POST /products`.
2. Lanzar el promopt: ¿Qué validaciones le faltan al endpoint POST /products? Lista cada una con el caso concreto que fallaría.
3. Lanzar el siguiente prompt: Agrega una función en src/app.js que valide el campo precio de un producto.
5. Crean `.github/copilot-instructions.md` con **al menos 4 reglas verificables** (por ejemplo `const` y `let` en vez de `var`, JSDoc obligatorio en cada función, nombres en español, validar la entrada).
6. **Verifican que se cargó:** *Open Customizations*, chat nuevo, *References*.
7. Crean una skill con `/create-skill`, o a mano en `.github/skills/revisar-endpoint/SKILL.md`, que revise un endpoint y devuelva una tabla de problemas, y la ejecutan con `/revisar-endpoint`.

**Parte 3: mejora un prompt (12 min)**

1. Ejecutan "hazme validaciones" tal cual en un Chat nuevo, sin contexto y guardan la respuesta en un archivo de notas. Normalmente es genérica: no sabe de qué validaciones hablas, ni en qué archivo, ni qué devolver.
2. Lo reescriben con contexto, intención, restricciones y ejemplo (diapositivas 29 y 30) y comparan.
3. La respuesta casi sirve: **iteran** con un mensaje de seguimiento preciso, sin empezar de cero.
4. Guardan el prompt vago, el mejorado y el mensaje de iteración.
5. Abre otro chat nuevo, adjunta src/app.js y escribe el prompt mejorado.
6. ![alt text](image.png)
7. Después del prompt, lanza lo siguiente: Está bien, pero el mensaje de error debe decir qué campo falló. Haz que devuelva todos los errores a la vez en un arreglo.
8. Entregable final: Ll prompt vago, el mejorado y el mensaje de iteración, y comparan las respuestas.
9. "Mientras más sepa Copilot de dónde, qué, cómo y con qué límites, menos tiene que adivinar."

**Señales de alerta**

- "Mi regla no funciona": casi siempre abrieron el mismo chat de antes. Debe ser un chat nuevo.
- El JSDoc no aparece aunque esté el archivo: la regla no lo pide de forma explícita.
- La skill no se reconoce: revisa el destino de la sesión y la ruta `.github/skills/<nombre>/SKILL.md`. Los prompt files solo funcionan en el harness Local.
- Reglas vagas como "escribe buen código": pídeles que las vuelvan verificables.

**Cierre (3 min):** muestra la diapositiva 26 ("guía, no garantía") y pregunta qué regla no se cumplió y cómo la reescribieron.

## Ejercicio 3: rescatar el script legacy (30 min)

**Diapositivas:** 29 a 31 (cómo entender código ajeno). Carpeta: `ejercicios/ej3-codigo-legacy/`. Se ejecuta con `node reporte_ventas.js ventas.csv` y debe mostrar el top 3 de vendedores, el ticket promedio por sucursal y el total.

**Teoría previa (10 min):** panorama con Ask, detalle por selección, mapa de dependencias y el reporte de bug (esperado, obtenido, reproducción). Regla: **primero la causa, después la corrección.**

**Solo para el instructor: los 3 bugs.** Ninguno detiene el programa.

| # | Bug | Cómo se ve | Cómo lo detectan |
| --- | --- | --- | --- |
| 1 | El ciclo usa `i < r.length - 1` y **omite la última venta** | Luis suma 3398 y debería sumar 5196. El total muestra 34113 y debería ser 35911 | Calcular a mano los totales por vendedor y el total general |
| 2 | El orden compara los totales como **texto**, no como números | Marta (17841) no aparece en el top 3, aunque es la primera. El top correcto es Marta, Ana (9475) y Luis (5196) | Calcular a mano el total de Marta |
| 3 | `Occidente` no tiene ventas y el promedio divide `0 / 0` | Imprime `NaN` en el ticket de Occidente | Leer la salida: aparece `NaN` |

**Parte 1: entender (10 min), sin leer el código antes**

1. Con el agente Ask: "Resume qué hace este script, sus entradas y sus salidas."
2. Seleccionan la función `f` y piden que la explique por bloques.
3. Piden nombres descriptivos para `f`, `d`, `r`, `t`, `g`, `s`, `k`.
4. Con el agente Agent (o adjuntando `ventas.csv`): "¿Qué columnas del CSV usa el script y en qué posición?"
5. Entregable: un párrafo de 3 a 5 líneas con **sus palabras.**

**Parte 2: diagnosticar y corregir (15 min)**

1. Ejecutan el script y revisan la salida: ¿algo parece raro?
2. Por cada problema, escriben el reporte de bug (esperado, obtenido, reproducción).
3. Piden a Copilot **la causa** antes de la corrección y aplican el arreglo.
4. **Verifican ejecutando otra vez** y calculando a mano el total de `Marta`.

**Parte 3: dejarlo mejor (5 min):** refactor con nombres descriptivos, funciones pequeñas y `const`/`let`, sin cambiar el resultado.

**Criterios:** los números coinciden con el cálculo manual, no aparecen `NaN` ni `Infinity`, y por cada bug anotaron qué fallaba, por qué y cómo lo detectaron.

**Señales de alerta**

- Un "arreglo" que convierte `NaN` en `0`: esconde el problema en vez de resolverlo. Es el ejemplo ideal para el cierre.
- Corrigen el bug 3 y creen que terminaron: el 1 y el 2 solo se ven calculando a mano.
- Aceptan el refactor sin comparar la salida con la versión corregida.

**Cierre (3 min):** ¿qué bug fue el más difícil de detectar y hubo algún arreglo de Copilot que ocultaba el problema?

## Ejercicio 4: descuentos con el agente y pruebas (55 min)

**Diapositivas:** 32 (agent mode), 33 (limitar alcance), 34 (pruebas en verde), 35 (cobertura) y 36 (el ejercicio). Proyecto: `src/`, la API Express de la farmacia. El módulo de teoría dura 20 min de agent mode y 10 de pruebas.

# Instructivo del Ejercicio 4: descuentos con el agente y pruebas
 
**Duración:** 55 minutos · **Proyecto:** `src/`, la API Express de la farmacia · **Herramienta:** GitHub Copilot (chat con modos Ask, Plan y Agent)
 
---
 
## 0. Antes de empezar: qué vamos a practicar (y qué no)
 
Este ejercicio **no es para aprender a programar descuentos**. Los descuentos son solo el pretexto.
 
Lo que practicamos es **dirigir a un agente**:
 
1. Pedirle un **plan** antes de que haga nada.
2. **Limitar su alcance** para que no toque lo que no debe.
3. **Revisar** lo que hace, paso por paso.
4. **Comprobar** que el resultado funciona con pruebas, y asegurarnos de que esas pruebas realmente sirven.
Al terminar, cada persona debe poder explicar con sus palabras:
 
- Por qué conviene planear antes de ejecutar.
- Qué pasa cuando el agente se sale del alcance y cómo detenerlo.
- Por qué una prueba que pasa no prueba nada si no puede fallar.
---
 
## 1. Los dos archivos de prompts
 
Este ejercicio usa **dos prompts**, y cada uno se lanza en un momento distinto:
 
| Archivo | Para qué sirve | Cuándo se usa | Modo del chat |
|---|---|---|---|
| **`main-prompt.txt`** | Pedir la lógica de descuentos (reglas de negocio + restricciones) | **Parte 1** (plan) y **Parte 2** (ejecución) | **Plan**, luego **Agent** |
| **`test-prompt.txt`** | Pedir las pruebas con Jest y supertest | **Parte 3** (pruebas) | **Agent** |
 
> **Regla de oro:** `main-prompt` construye, `test-prompt` comprueba. Nunca se lanzan al mismo tiempo ni en el mismo paso.
 
### Los tres modos del chat
 
| Modo | Qué hace | ¿Toca archivos? | Cuándo usarlo |
|---|---|---|---|
| **Ask** | Responde preguntas y explica código | No | Entender algo antes de actuar |
| **Plan** | Investiga y propone un plan paso a paso | No (solo propone) | Antes de cualquier cambio de varios archivos |
| **Agent** | Ejecuta: edita archivos, corre comandos, itera | Sí, con tu aprobación | Después de revisar el plan |
 
> *Edit* aparece en versiones anteriores, pero está deprecado. Si lo ves, usa Agent.
 
**Flujo del ejercicio:** Plan (se lee y se ajusta) → Agent (se ejecuta con control) → Ask (si algo no se entendió).
 
> **Plan piensa y Agent hace.** Si saltas el plan, el agente decide por ti. El plan es tu oportunidad de corregirlo antes de que toque un archivo.
 
---
 
## 2. Contenido de `main-prompt.txt`
 
Este prompt tiene **dos bloques que se pegan juntos**:
 
- **Reglas de negocio:** *qué* debe hacer el código.
- **Restricciones:** *dónde* y *hasta dónde* puede actuar el agente.
La frase "la lógica va en un `src/descuentos.js` nuevo" **es una instrucción dentro del prompt**. Le dice al agente en qué archivo escribir. Nadie escribe `descuentos.js` a mano: el agente lo crea a partir de este prompt.
 
Guarda esto en un archivo llamado `main-prompt.txt` (puedes ajustarlo si ya tienes tu versión):
 
```text
Necesito agregar descuentos al endpoint POST /orders de la API Express de la farmacia.
 
REGLAS DE NEGOCIO
- Descuento por volumen: de 5 a 9 piezas, 5 %; 10 o más, 10 %.
- Cupones SALUD10 (10 %) y ADULTOMAYOR15 (15 %), sin distinguir mayúsculas de minúsculas.
- Cupón vencido o inexistente: responder 400.
- Volumen y cupón se suman, con un tope total de 20 %.
- Si algún producto requiere receta, el pedido necesita el campo "receta"
  con un folio no vacío; si no, responder 400.
- "cantidad" debe ser un entero mayor que cero; si no, responder 400.
- La respuesta incluye: subtotal, descuento, porcentaje_descuento y total.
 
RESTRICCIONES
- La lógica va en un src/descuentos.js nuevo.
- Solo se modifican src/app.js, src/descuentos.js y archivos de pruebas.
- No se tocan los endpoints de /products.
- No se agregan dependencias.
 
Dame un plan paso a paso. No cambies ningún archivo todavía.
```
 
### Por qué las reglas se dan "tal cual"
 
1. **Evitan discutir requisitos.** Si cada quien inventara las reglas, el tiempo se iría en decidir qué construir y no en practicar cómo dirigir al agente.
2. **Hacen comparables los resultados.** Todos tienen la misma definición de "correcto", y las pruebas se escriben contra reglas conocidas.
3. **Practican traducir reglas a un prompt.** Una regla bien escrita (con números, casos límite y qué devuelve) produce un mejor plan que una descripción vaga.
---
 
## 3. Contenido de `test-prompt.txt`
 
Guarda esto en un archivo llamado `test-prompt.txt`:
 
```text
Escribe pruebas con Jest para el módulo de descuentos del archivo adjunto src/descuentos.js, y pruebas de integración con supertest para el endpoint POST /orders de src/app.js.
 
Dónde:
- Pruebas del módulo: src/tests/descuentos.test.js
- Pruebas del endpoint: src/tests/orders.test.js
 
Reglas de negocio que debes cubrir:
- Descuento por volumen: de 5 a 9 piezas, 5 %; 10 o más, 10 %; menos de 5, sin descuento.
- Cupones SALUD10 (10 %) y ADULTOMAYOR15 (15 %), sin distinguir mayúsculas de minúsculas.
- Cupón vencido o inexistente: respuesta 400.
- Volumen y cupón se suman, con un tope total de 20 %.
- Si algún producto requiere receta, el pedido necesita el campo receta con un folio no vacío; si no, 400.
- cantidad debe ser un entero mayor que cero; si no, 400.
- La respuesta incluye subtotal, descuento, porcentaje_descuento y total.
 
Estilo:
- Usa test.each para los casos de frontera.
- Incluye al menos un caso borde por función.
 
Casos borde obligatorios:
- 4 y 5 piezas, y 9 y 10 piezas.
- Descuento que supera el tope de 20 %.
- Receta ausente, vacía y solo con espacios.
- cantidad negativa, cero y decimal.
- Cupón en minúsculas, vencido e inexistente.
- Pedido con subtotal cero.
 
Restricciones:
- No modifiques src/descuentos.js ni src/app.js.
- No agregues dependencias nuevas.
- Si una prueba falla, NO cambies el código ni la prueba todavía.
 
Ejecuta las pruebas con npm test y dime cuáles pasan y cuáles fallan. Para cada fallo, explica si el error está en la prueba o en el código, y por qué. Espera mi confirmación antes de corregir.
```
 
### Qué hace especial a este prompt
 
- **Dice dónde** va cada archivo de pruebas.
- **Repite las reglas de negocio**, para que las pruebas se escriban contra la definición correcta y no contra lo que el código "ya hace".
- **Pide casos borde concretos** (4 vs. 5 y 9 vs. 10 piezas, el tope de 20 %, receta con espacios, etc.).
- **Prohíbe corregir sin permiso.** Esto evita el error más peligroso: que el agente cambie la prueba para que pase en lugar de arreglar el código.
- **Obliga a explicar cada fallo** (¿está en la prueba o en el código?) antes de tocar nada.
---
 
## 4. Paso a paso de la práctica
 
### Preparación (2 min)
 
Antes de cualquier prompt, guarda tu avance para poder volver si algo sale mal:
 
```bash
git add -A && git commit -m "Antes del ejercicio 4"
```
 
> Sin este commit no puedes deshacer. Si alguien no lo hizo, enséñale `git restore`.
 
---
 
### PARTE 1: Planear (10 min)
 
**Prompt que se lanza:** `main-prompt.txt` · **Modo:** **Plan**
 
1. Abre el chat y cambia el selector a **Plan**.
2. Pega el contenido completo de `main-prompt.txt` (reglas **y** restricciones).
3. Lee el plan con calma.
4. **Ajusta al menos una cosa.** Por ejemplo, la estructura de datos de los cupones: arreglo, objeto, con fecha de vencimiento, etc. Pídelo en el chat y deja que el plan se actualice.
5. **No ejecutes todavía.**
**Lo que debes ver:** un plan que menciona `src/descuentos.js` nuevo, cambios en `src/app.js`, y que **no** menciona `/products` ni instalar paquetes.
 
**Señal de alerta:** el plan incluye instalar una librería o modificar `/products`. Dile que lo corrija antes de avanzar.
 
---
 
### PARTE 2: Ejecutar con control (20 min)
 
**Prompt que se lanza:** el plan ya ajustado (viene de `main-prompt.txt`) · **Modo:** **Agent**
 
1. Cambia el selector a **Agent**. Si el plan quedó listo, pide que lo ejecute.
2. **No actives la aprobación automática.** Esto es clave.
3. **Lee cada comando de terminal** antes de aprobarlo.
4. Revisa los cambios (diffs) **archivo por archivo**.
5. **Practica Undo** en al menos un cambio que no te guste.
6. **Prueba un checkpoint:** restaura uno (volver a un punto anterior de la sesión) y avanza de nuevo.
7. Si la sesión se alarga, usa `/compact` (ver sección 6) y **repite las restricciones**.
8. Verifica con `git status` que **solo** se tocaron estos archivos:
   - `src/app.js`
   - `src/descuentos.js`
   - archivos de pruebas
9. Prueba a mano:
   - Terminal 1: `npm start`
   - Terminal 2: `curl -X POST localhost:5000/orders` (con el cuerpo del pedido)
10. **Guarda tu avance** con un commit de la versión que funciona:
```bash
git add -A && git commit -m "Descuentos funcionando"
```
 
> Este commit es indispensable: lo necesitas para la mutación del paso 5 de la Parte 3.
 
**Señales de alerta en esta parte:**
 
| Qué pasa | Qué hacer |
|---|---|
| El agente instala paquetes o edita `/products` | Rechaza el cambio y acota el prompt |
| Quieres saltarte la revisión de comandos | Detente: ahí está el aprendizaje |
| `git status` muestra archivos no permitidos | Usa Undo o `git restore` sobre ellos |
 
---
 
### PARTE 3: Pruebas en verde (25 min)
 
#### Paso 1: Pedir las pruebas (5 min)
 
**Prompt que se lanza:** `test-prompt.txt` · **Modo:** **Agent**
 
1. **Adjunta** al chat los dos archivos que el prompt menciona:
   - `src/descuentos.js`
   - `src/app.js`
2. Pega el contenido completo de `test-prompt.txt`.
3. **Lee las pruebas antes de ejecutarlas.**
> El prompt le pide al agente correr `npm test`. Como los comandos de terminal piden tu aprobación, **aprovecha ese momento**: antes de aprobar `npm test`, abre los archivos de prueba y léelos.
 
**Lo que debes ver:** dos archivos nuevos, `src/tests/descuentos.test.js` y `src/tests/orders.test.js`, con uso de `test.each`.
 
#### Paso 2: Ejecutar y analizar fallos (7 min)
 
El mismo `test-prompt.txt` ya pidió ejecutar `npm test` y **esperar tu confirmación**. Entonces:
 
1. Aprueba el comando `npm test`.
2. El agente te dirá qué pasa y qué falla, y **por cada fallo explicará si el error está en la prueba o en el código**.
3. **Tú decides** qué corregir. Hazlo **uno por uno** hasta llegar a verde.
Prompt de seguimiento para corregir un fallo (cópialo y cambia el nombre de la prueba):
 
```text
Corrige solo el fallo de "<nombre de la prueba>". El error está en <la prueba / el código>.
Cambia únicamente lo necesario, no toques otras pruebas y vuelve a ejecutar npm test.
```
 
**Señal de alerta:** el agente cambia la **prueba** para que pase, cuando el error estaba en el **código**. Recházalo y recuérdale: *"Las reglas de negocio mandan; corrige el código, no la prueba."*
 
#### Paso 3: Casos borde (5 min)
 
**Modo:** Agent o Ask.
 
Tu `test-prompt.txt` ya incluye los casos borde obligatorios. Aun así, el objetivo de este paso es **comprobar que de verdad se cubrieron**. Lanza primero este prompt:
 
```text
Revisa las reglas de negocio y dime cuáles NO están cubiertas por las pruebas actuales.
Solo dame la lista, no modifiques nada todavía.
```
 
Luego, con la lista en la mano, agrega **solo lo que falte**:
 
```text
Agrega únicamente las pruebas que faltan de esa lista. No cambies las que ya existen.
```
 
Casos que debe haber al final:
 
- 4 vs. 5 piezas, y 9 vs. 10 piezas
- Tope de 20 %
- Receta ausente, vacía o con solo espacios
- Cantidad negativa, cero o decimal
- Cupón vencido, inexistente o en minúsculas
- Subtotal cero
#### Paso 4: Cobertura (3 min)
 
Ejecuta en la terminal:
 
```bash
npx jest --selectProjects server --coverage --collectCoverageFrom=src/descuentos.js
```
 
Lee dos datos:
 
- **% Lines:** debe ser **mayor o igual a 85 %**.
- Si está bajo, mira **Uncovered Line #s**: son las líneas que ninguna prueba ejecuta.
Si falta cobertura, pide al agente pruebas **solo** para esas líneas.
 
#### Paso 5: Mutación manual (4 min)
 
Aquí está la lección más importante de todo el ejercicio.
 
1. Abre `src/descuentos.js` y cambia un `>=` por `>` (por ejemplo, en la regla de 10 o más piezas).
2. Ejecuta `npm test`.
3. Interpreta el resultado:
| Resultado | Qué significa | Qué hacer |
|---|---|---|
| **Alguna prueba falla** | Tus pruebas detectan errores | Perfecto |
| **Ninguna falla** | Las pruebas son débiles | Agrega el caso de frontera que faltaba |
 
4. Revierte el cambio:
```bash
git restore src/descuentos.js
```
 
> **Mensaje clave:** la cobertura mide qué líneas se ejecutaron, **no** si las pruebas detectan errores. La mutación lo demuestra: puedes tener 90 % de cobertura y aun así no notar un error.
 
---
 
## 5. Criterios para saber que terminaste
 
- [ ] `npm test` en verde.
- [ ] Cobertura de `descuentos.js` mayor o igual a 85 %.
- [ ] `git status` solo muestra archivos permitidos.
- [ ] La mutación hizo fallar **al menos una** prueba.
- [ ] Cupón vencido, cantidad negativa y receta sin folio devuelven `400`.
---
 
## 6. El comando `/compact`
 
Cada conversación con el agente acumula mensajes, diffs y salidas de terminal. Cuando se alarga, el chat **pierde el hilo**: olvida restricciones, repite cosas o responde peor.
 
`/compact` **resume la conversación** para liberar espacio y conservar lo esencial, sin empezar desde cero.
 
- **Cuándo usarlo:** la sesión ya es larga, o el agente empieza a olvidar lo acordado.
- **Cómo:** escribe `/compact` en el chat.
- **Después de compactar:** vuelve a escribir las restricciones. Un resumen puede perder detalles.
Prompt para repetir las restricciones después de compactar:
 
```text
Recuerda las restricciones: solo se modifican src/app.js, src/descuentos.js y archivos de pruebas.
No se tocan los endpoints de /products. No se agregan dependencias.
```
 
> **Alternativa:** si el tema cambia por completo, un chat nuevo es mejor que compactar.
>
> *Compactar es sacarle un resumen a la conversación. No es mágico: verifica que el agente siga respetando lo que pediste.*
 
---
 
## 7. Resumen rápido: qué prompt lanzar y cuándo
 
| Momento | Archivo / prompt | Modo | Resultado esperado |
|---|---|---|---|
| Parte 1 | `main-prompt.txt` | Plan | Un plan que lees y ajustas (sin tocar archivos) |
| Parte 2 | El plan ajustado | Agent | `descuentos.js` creado y `app.js` modificado, solo con archivos permitidos |
| Parte 3, paso 1 y 2 | `test-prompt.txt` | Agent | Dos archivos de pruebas y reporte de fallos, sin correcciones |
| Parte 3, paso 2 | Prompt de corrección | Agent | Fallos corregidos de uno en uno |
| Parte 3, paso 3 | "Lista de reglas sin cubrir" y luego "agrega lo que falte" | Agent / Ask | Casos borde completos |
| Parte 3, paso 4 | Comando de cobertura (terminal) | n/a | % Lines mayor o igual a 85 % |
| Parte 3, paso 5 | Cambio manual `>=` a `>` (terminal) | n/a | Al menos una prueba falla |
| Cuando la sesión se alarga | `/compact` y luego restricciones | cualquiera | El agente retoma el hilo |
 
---
 
## 8. Cierre (3 min)
 
Escribe una reflexión de **tres líneas**:
 
1. ¿Qué hizo el agente que **no** pediste?
2. ¿Qué corregiste?
3. ¿Qué harías distinto en el prompt la próxima vez?
---
 
## 9. Guía para quien facilita (señales de alerta)
 
| Señal | Qué hacer |
|---|---|
| El agente instala paquetes o edita `/products` | Viola las restricciones: que lo rechacen y acoten el prompt |
| El agente modifica la **prueba** para que pase | Que lo detengan y exijan corregir el **código** |
| Alguien salta el plan y ejecuta de inmediato | Pregunta: *"¿Qué habría pasado con un plan revisado?"* |
| Alumnos sin commit previo no pueden deshacer | Enséñales `git restore` |
| Después de `/compact` el agente vuelve a tocar archivos no permitidos | Repetir las restricciones |
 
### Frases para decir en voz alta
 
- *"Plan piensa y Agent hace. Si saltas el plan, el agente decide por ti."*
- *"Una prueba que pasa no prueba nada si no puede fallar."*
- *"Compactar es sacarle un resumen a la conversación: verifica que el agente siga respetando lo que pediste."*
### Demo previa sugerida (8 min)
 
Antes de que los alumnos empiecen, muestra el flujo completo con un ejemplo distinto:
 
1. En **Plan**, pide: *"Agrega el campo `stock_minimo` a los productos y un endpoint `GET /products/bajo-stock`."*
2. Ajusta el plan.
3. Ejecútalo en **Agent**.
4. Recorre los diffs, **rechaza un cambio** y **restaura un checkpoint**.
5. Deja claro que **no se activa la aprobación automática**.
 

## Ejercicio 5: del mockup a React (30 min + 5 de teoría)

**Diapositivas:** 37 (del mockup al componente) y 37 (el ejercicio). Archivos: `ejercicios/ej5-imagen-a-codigo/mockup-catalogo.png` y `web/`. Necesitan un **modelo con visión**; compruébalo antes, porque no todos los modelos leen imágenes.

**Requisitos del componente:** `web/Catalogo.jsx` renderizado desde `App.jsx`; tarjetas cargadas con `fetch` dentro de `useEffect` desde `GET /products`; etiqueta **"Requiere receta"** como en el mockup; filtro de categoría con `?categoria=`; búsqueda por nombre; solo React y CSS propio, sin librerías de componentes ni de estilos.

**Antes de empezar (2 min):** muestra cómo adjuntar la imagen (Add Context o arrastrarla al chat) y cómo levantar todo en **dos terminales**: `npm start` (API, puerto 5000) y `npm run dev` (Vite, puerto 5173).

**Parte 1: primera versión (10 min)**

1. Seleccionan un modelo con visión y adjuntan `mockup-catalogo.png`.
2. Con el agente Agent escriben un prompt con **contexto, intención y restricciones**: crear `web/Catalogo.jsx` (y su CSS) y usarlo desde `web/App.jsx`.
3. Revisan los diffs y abren `http://localhost:5173`.

**Parte 2: comparar e iterar (15 min)**

1. Ponen el mockup junto a su página y **anotan 3 diferencias visuales concretas** (color del botón, espaciado, tamaño de la etiqueta).
2. Iteran **dos veces** con mensajes precisos: 
    1. Lanzas el siguiente prompt: En escritorio las tarjetas deben ir en 3 columnas con el mismo espaciado del mockup. La etiqueta "Requiere receta" debe tener el mismo color y tamaño que en la imagen.
    2. Lanzas otro prompt: Agrega un estado vacío ("No se encontraron productos") cuando la búsqueda no tenga resultados.
    3. Lanzas otro prompt: Si la API falla, muestra un mensaje de error claro y un botón para reintentar.
    4. Lanzas el ultimo prompt: Haz el diseño responsivo: 1 columna en celular, 2 en tableta y 3 en escritorio.

**Parte 3: revisión (5 min)**

- ¿Pinta con JSX o usa `dangerouslySetInnerHTML`? (riesgo de XSS)
- ¿El `useEffect` limpia la petición si el componente se desmonta o el filtro cambia?
- ¿Funciona con teclado, y el buscador y el selector tienen etiqueta accesible?
- ¿Maneja el error si la API falla?
- Si sobra tiempo: una prueba con React Testing Library que simule `fetch`.

**Criterios:** el catálogo muestra los 6 productos con nombre, categoría y precio; el filtro y la búsqueda funcionan; anotaron 3 diferencias y corrigieron al menos 2; hay estado vacío, de error o diseño responsivo; identificaron al menos 1 problema de calidad; `npm test` sigue en verde.

**Señales de alerta**

- Usan un modelo sin visión y el resultado no se parece al mockup.
- Solo levantaron Vite y la API no está corriendo, así que el catálogo sale vacío.
- Aceptan la primera versión sin comparar contra el mockup.
- Añaden una librería de estilos o de componentes: viola la restricción.

**Cierre (3 min):** ¿qué problema de calidad encontraron en el código generado y no se veía en la pantalla?

## Demo del bloque 10 y ejercicio opcional

**Diapositivas:** 39 (cloud agent), 40 (code review y MCP) y 41 (ejercicio opcional). Es una **demo del instructor** de 25 minutos: los alumnos observan, no ejecutan.

### Propósito

Hasta ahora todo pasó dentro del editor. Este bloque muestra que Copilot también trabaja **en GitHub**, alrededor del código: resume cambios, hace tareas por su cuenta y revisa. El mensaje es el mismo del día: Copilot propone, **tú revisas y decides**.

### Conceptos (6 min, antes de la demo)

Explícalos en este orden, porque cada uno se apoya en el anterior. Una frase y un ejemplo, sin diapositivas largas.

**1. Pull request (PR)**
Una propuesta de cambio. Trabajas en una rama aparte, y el PR le pide al equipo: "revisen estos cambios antes de mezclarlos en la rama principal". Contiene los archivos modificados (diff), una descripción y los comentarios de la revisión.
*Qué decir:* "El PR es donde otra persona (o Copilot) mira tu código antes de que llegue a producción."

**2. Code review (revisión de código)**
Alguien lee los cambios de un PR y deja comentarios o los aprueba. Con Copilot, lo agregas como **revisor** del PR y él comenta posibles errores y mejoras.
*Qué decir:* "Copilot es un segundo par de ojos, no el aprobador. Puede dejar falsos positivos o no encontrar nada. La decisión de aprobar sigue siendo tuya."

**3. Cloud agent (agente en la nube)**
Es Copilot trabajando **en GitHub, no en tu editor**. Le asignas un issue, trabaja en segundo plano en su propio entorno, crea una rama y abre un PR con lo que hizo. Tú lo revisas como el de cualquier compañero. A diferencia del modo Agent del IDE, **no estás presente mientras trabaja**.
*Qué decir:* "Agent en VS Code trabaja contigo, al lado. El cloud agent trabaja solo y te entrega un PR. Por eso el issue debe estar muy bien escrito: no puede preguntarte a mitad del camino."

**4. MCP (Model Context Protocol)**
Un estándar para **conectar a Copilot con herramientas y fuentes de datos externas** mediante servidores. Sin MCP, Copilot solo conoce lo que tiene entrenado y lo que ve en tu proyecto. Con MCP puede consultar documentación actual, una base de datos, un sistema de tickets, etc.
*Qué decir:* "Es como un conector USB para la IA. Cada servidor MCP le da una capacidad nueva. Por eso hay que instalar solo servidores de fuentes de confianza: lo que conectas puede leer o hacer cosas."

### Preparación (antes del día del curso)

**Dónde se hace todo:** en un **repositorio de GitHub de demostración** (puede ser una copia del repo maestro en tu cuenta u organización). El cloud agent y el code review viven en GitHub, así que no funcionan con un repo solo local.

**1. Revisa los requisitos**
- Tu plan debe incluir el cloud agent (puede requerir plan de pago).
- En Business y Enterprise, un administrador debe haberlo habilitado en la organización y en el repositorio. Si no ves a Copilot entre los *Assignees*, es lo primero que hay que revisar.
- Haz la prueba **al menos un día antes**: tarda varios minutos y consume créditos.

**2. Crea el issue**
Ve al repositorio de demo → pestaña **Issues** → **New issue**. Escríbelo como si lo recibiera alguien que no puede hacerte preguntas: contexto, qué hacer, criterios de aceptación y restricciones. Después, en el panel derecho, en **Assignees**, selecciona **Copilot**.

Ejemplo de issue (ajústalo a tu repo antes de usarlo):

```
Título: Validar que el precio sea positivo al crear un producto

Contexto
POST /products acepta cualquier valor en `precio`, incluso cero o negativos.
La API está en `src/` (Express, CommonJS) y las pruebas usan Jest + supertest.

Qué hacer
- Rechazar con 400 y un mensaje claro si `precio` no es un número mayor que cero.
- Agregar pruebas en `src/tests/` para precio válido, cero, negativo y texto.

Criterios de aceptación
- `npm test` en verde.
- No se modifica ningún otro endpoint.
- No se agregan dependencias.

Restricciones
- Solo se tocan `src/app.js` y archivos de prueba.
- Sin datos reales: todo es ficticio.
```

Elige una tarea **pequeña y acotada**. Una tarea grande tarda más, cuesta más y es más difícil de revisar en vivo. Evita el mismo tema del Ejercicio 4 para que no se confundan.

**3. Deja el PR del agente listo**
Cuando termine, el agente abre un PR (normalmente un borrador, en una rama propia). Revísalo tú antes del curso: ten claro qué cambió y qué pedirías ajustar.

**4. Prepara el PR de respaldo para el code review**
Copilot puede no dejar ningún comentario, así que ten un PR con errores deliberados. Una opción rápida es crear una rama que agregue los archivos de `ejercicios/ej-opcional-revision-pr/` (`ajusteStock.js` y su prueba) y abrir un PR hacia la rama principal. Ese código ya tiene errores intencionales.

**5. Prepara MCP**
Crea `.vscode/mcp.json` con el servidor de Microsoft Learn y comprueba que conecta en tu cuenta. Una política de la organización puede bloquear MCP.

```json
{
  "servers": {
    "microsoft-learn": {
      "type": "http",
      "url": "https://learn.microsoft.com/api/mcp"
    }
  }
}
```

### Guion de la demo (25 min)

| Min | Qué | Qué decir o hacer |
|---|---|---|
| 0–6 | **Conceptos** | PR, code review, cloud agent y MCP (sección anterior). |
| 6–10 | **Resumen de PR** | Crea un PR y usa el botón de Copilot en la descripción. Léelo antes de publicarlo: si dice algo que no hiciste, corrígelo. |
| 10–15 | **Cloud agent** | Muestra el issue ya asignado y el PR que generó (no esperes en vivo). Recorre el diff como en cualquier PR. Deja un comentario con `@copilot` pidiendo un ajuste pequeño y muestra que responde. |
| 15–20 | **Code review** | Abre el PR de respaldo → **Reviewers** → agrega a **Copilot**. Muestra que sus comentarios son de tipo *Comment* (no aprueban ni bloquean), la opción **Fix with Copilot** y que consume créditos y minutos de Actions. Si no deja comentarios, dilo y úsalo como lección. |
| 20–25 | **MCP** | Con `mcp.json` listo, pregunta en el chat (modo Agent): *"Según la documentación oficial de Microsoft Learn, ¿cómo configuro una variable de entorno en Azure App Service?"* Muestra que consultó la fuente. Recuerda instalar solo servidores de confianza. |

**Qué debe quedar claro al cierre:** el cloud agent y el code review **entregan propuestas**, no decisiones. Siempre hay una persona que revisa y aprueba.

### Ejercicio opcional: revisar un PR (20 min, fuera de la agenda)

`ejercicios/ej-opcional-revision-pr/`

1. Leen `DESCRIPCION_DEL_PR.md` y el código de `ajusteStock.js`, **sin corregir nada** en las partes 1 y 2.
2. Ejecutan `npm run test:ej -- ej-opcional` y prueban la app con `node ejercicios/ej-opcional-revision-pr/demoApp.js` (puerto 5001).
3. Anotan cada hallazgo con qué, dónde, gravedad y cómo lo comprobaron.
4. Piden una revisión a Copilot **después** de anotar los suyos y comparan en una tabla (qué encontró cada uno, falsos positivos, qué verificaron ejecutando).
5. Deciden: aprobar, aprobar con cambios o pedir cambios, con un comentario de 3 a 5 líneas.

**Cuándo usarlo:** para quien termine un ejercicio antes o como tarea posterior. Si vas justo de tiempo, omítelo sin problema.

### Señales de alerta

- Copilot no aparece entre los *Assignees*: el cloud agent no está habilitado en la organización o el repo.
- El agente de la nube tarda más de lo esperado: por eso se prepara con anticipación.
- El code review no deja comentarios: usa el PR de respaldo.
- MCP no conecta: puede ser una política de la organización. Ten una captura de pantalla de respaldo.

### Cierre del día (diapositivas 45 y 46)

Tres ideas para llevarse (revisa, acota, itera), la regla de oro (si no puedes explicar lo que hace una sugerencia, no la aceptes) y recordar que su copia del repo queda con su propio historial de commits.
