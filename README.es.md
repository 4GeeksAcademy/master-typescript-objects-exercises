<!-- hide -->
<div align="center">

# Master TypeScript: Objetos

![Certificado por 4Geeks Academy](https://img.shields.io/badge/certificado%20por-4Geeks%20Academy-2563eb?style=flat-square)
![Autocorregido con LearnPack](https://img.shields.io/badge/autocorregido-LearnPack-2563eb?style=flat-square)
[![Abrir en Codespaces](https://img.shields.io/badge/abrir%20en-Codespaces-fb5a1f?style=flat-square)](https://codespaces.new/4GeeksAcademy/master-typescript-objects-exercises)

</div>

_Estas instrucciones también están disponibles en [English](https://github.com/4GeeksAcademy/master-typescript-objects-exercises/blob/HEAD/README.md) :us:_

<!-- endhide -->

**Master TypeScript: Objetos** es un paquete interactivo y autocorregido con **55 retos de TypeScript** (carpetas `001` a `055`) más una guía de bienvenida. Escribes tu respuesta dentro de `app.ts`, LearnPack la transpila y lanza contra ella **354 pruebas automáticas de Jest**. Los temas van desde leer y borrar propiedades hasta interfaces, campos opcionales, inventarios anidados y paso por valor frente a paso por referencia. La dificultad es intermedia y cada enunciado viene en español y en inglés.

<!-- hide -->

## 📋 Sobre este tutorial

- **Dificultad:** intermedia (`INTERMEDIATE` en `learn.json`)
- **Ejercicios:** 55 ejercicios corregidos más una página de orientación `00-Welcome`
- **Pruebas automáticas:** 354 tests de Jest en total, entre 3 y 18 por ejercicio
- **Tecnologías:** TypeScript 5.9 en modo `strict`, Node.js, Jest 29.7.0 y LearnPack
- **Modo de corrección:** `isolated`, cada ejercicio se evalúa por separado
- **Idiomas:** español e inglés (`README.es.md` y `README.md` en cada carpeta)
- **Dónde se ejecuta:** GitHub Codespaces, Gitpod o tu propia máquina

<!-- endhide -->

## 🎯 ¿Qué vas a aprender?

Todo el paquete gira alrededor de una idea: en TypeScript un objeto no es un saco de claves, es una **forma que declaras de antemano**. Estos 55 ejercicios te obligan a practicar esa forma desde todos los ángulos.

- Leer, añadir y borrar propiedades con notación de corchetes, `for...in` y `delete`
- Declarar y consumir tipos `interface`: 10 ejercicios te entregan la interfaz ya escrita (`Person`, `CustomerData`, `Shoe`, `InventoryItem`, `UserProfile`, `Profile`, `Book`, `ComparisonResult`) y esperan que tu función la respete
- Propiedades opcionales (`nickname?: string`) y valores de reserva seguros con `??`
- Tipos de diccionario y firmas de índice como `Record<string, unknown>` o `{ [key: string]: { visits: number } }`
- Trabajar con arrays que viven *dentro* de un objeto: filtrarlos, promediarlos, elevarlos al cuadrado, buscar el mayor y el menor
- Convertir entre formas en las dos direcciones: de array a objeto y de objeto a lista de pares
- Datos anidados: un inventario de diseñadores, cada uno con su lista de zapatos, aplanado en una matriz
- Mutación frente a inmutabilidad, y por qué `{ ...book, title: newTitle }` no es lo mismo que `book.title = newTitle`
- Paso por valor en los primitivos frente a paso por referencia en los objetos
- Leer la salida del compilador: tu `app.ts` se compila antes de cada ejecución, así que un archivo que no compila detiene los tests antes de empezar

## 👀 ¿Qué vas a construir?

Cada ejercicio es una función pequeña (o una clase) que escribes desde cero dentro de `app.ts`. Esto es lo que piden de verdad los 55 ejercicios:

- **`001`–`005`, propiedades básicas.** `getProperty`, `addProperty`, `removeProperty`, `addFullNameProperty` (componer un `fullName` a partir de dos claves ya existentes) y `addObjectProperty` (anidar un objeto dentro de otro).
- **`006`–`008`, booleanos a partir de una interfaz.** Dada una `Person { age: number }`, decidir si esa persona ya puede conducir (16), votar (18) o beber (21) en Estados Unidos.
- **`009`–`018`, añadir un array y después limpiar.** El `009` engancha un array a una clave; del `010` al `013` y del `015` al `018` se eliminan propiedades del objeto (números por encima o por debajo de un límite, cadenas de más de *n* caracteres, valores pares, valores impares, arrays, números, cadenas); y el `014` cuenta cuántas claves tiene el objeto.
- **`019`–`035`, arrays guardados dentro de una propiedad.** Primer elemento, elemento n y último; todos menos el último; el elemento de un índice concreto; los valores iguales a 10, menores que 100 o mayores que 10; palabras de longitud impar y de longitud par; números pares e impares; valores al cuadrado; el promedio; el producto de todos los elementos; el menor y el mayor.
- **`036`–`038`, seleccionar y contar.** `select` devuelve un *objeto* nuevo que conserva solo las claves presentes a la vez en un array y en un objeto; `getSumOfAllElementsAtProperty` suma todos los elementos del array guardado en una clave; `countAllCharacters('banana')` devuelve `{ b: 1, a: 3, n: 2 }`.
- **`039`–`044`, cambio de forma.** Tres transformaciones de array a objeto (`transformFirstAndLast`, `fromListToObject`, `transformEmployeeData`) y tres de objeto a array (`getAllKeys`, `listAllValues` y `convertObjectToList`, que devuelve `[['name', 'Holly'], ['age', 35]]`).
- **`045`, `greetCustomer`.** Consultar un objeto con los clientes de un restaurante y devolver un saludo distinto para quien llega por primera vez, para quien ha venido una vez y para quien repite.
- **`046`, `PhoneNumberFormatter`.** Un esqueleto de clase con seis métodos (`render`, `getAreaCode`, `getExchangeCode`, `getLineNumber`, `parenthesize` y `slice`) que debe convertir `[6,5,0,8,3,5,9,1,7,2]` en `"(650) 835-9172"`. Dejar métodos sin usar va justo en contra de lo que pide el enunciado.
- **`047`, `findLongestPalindrome`.** En `"My dad is a racecar athlete"` la respuesta es `"a racecar a"`: los espacios cuentan, las mayúsculas no, y si hay empate gana el último. La suite también busca por nombre los auxiliares `reverseString` e `isPalindrome`, así que las tres funciones tienen que existir.
- **`048`–`051`, Fashion Inventory.** Un proyecto en cuatro partes sobre datos anidados de diseñadores y zapatos: aplanar todo el catálogo en una matriz (`048`), calcular el precio medio por diseñador (`049`), quedarse solo con los zapatos cuyo nombre contiene `black` (`050`) y localizar la palabra `lace` dentro del nombre de cada zapato junto con su índice (`051`).
- **`052`–`055`, el final en clave TypeScript.** Construir un objeto que cumpla la interfaz `UserProfile`, resolver un `nickname` opcional, renombrar un libro **sin tocar el objeto original** y devolver un `ComparisonResult` que demuestre si una copia comparte referencia con su origen.

## 🎓 ¿Qué necesitas antes de empezar?

- Soltura con lo básico de JavaScript: variables, `if`, bucles, funciones y métodos de array como `map`, `filter` o `reduce`. El paquete es de nivel intermedio y no enseña sintaxis desde cero.
- Manejar objetos literales y la notación de punto y de corchetes. Si `obj['key']` te suena raro, empieza antes por un paquete introductorio de JavaScript.
- Una cuenta de GitHub si quieres el entorno de un clic con Codespaces o Gitpod. En ese caso no instalas nada en tu ordenador.
- Para trabajar en local: Node.js (el contenedor de desarrollo usa Node 22) además de LearnPack y Jest instalados de forma global.
- No hace falta experiencia previa con TypeScript, aunque ayuda saber qué es una anotación de tipo: el `tsconfig.json` del repositorio corre en modo `strict`, así que `npm run typecheck` y tu editor van a señalar los tipos flojos.

## ✅ ¿Cómo funciona la corrección automática?

La corrección es real, no una lista de verificación. Cada uno de los 55 ejercicios tiene su `test.js` con una suite de Jest, 354 tests en total, y el ciclo es este:

1. Editas `app.ts`, el único archivo que debes tocar.
2. Al pulsar **Run** o **Test**, el plugin de TypeScript incluido compila tu archivo con la API del compilador de TypeScript y escribe el resultado en `app.js`. Si tu archivo no compila, recibes un mensaje de compilación con archivo, línea y código `TS` en lugar del informe de tests.
3. Después Jest carga `app.js` con `rewire` y extrae tu función por su nombre exacto, así que el identificador que declares tiene que coincidir con el que pide el test.
4. Cada test usa una entrada nueva y muchos ejercicios incluyen un segundo juego de datos para que las respuestas escritas a mano fallen. Solo el ejercicio `046` lanza 18 tests distintos.

Este es un fragmento real del corrector del ejercicio `052`:

```js
const buildUserProfile = rewire('./app.js').__get__('buildUserProfile');
expect(buildUserProfile('Sam', 18)).toEqual({ name: 'Sam', age: 18, isAdult: true });
```

Un ejercicio se da por superado cuando todos los tests de su archivo están en verde. Además, un workflow de GitHub Actions ejecuta `learnpack audit` en cada push a `main`, así que un ejercicio roto se detecta antes de llegar a ti.

> 💡 `app.js` se sobrescribe a partir de `app.ts` cada vez que ejecutas los tests. Si escribes tu solución en `app.js`, desaparecerá sin previo aviso.

## 💡 ¿Qué errores conviene evitar?

Todos salen de los archivos de test del repositorio, no de suposiciones.

- **Devolver no es lo mismo que imprimir.** Todos los ejercicios `get*` comprueban el valor devuelto: `expect(getProperty(person, 'name')).toEqual('Alex')`. Un `console.log` dentro de tu función no aprueba ni un test.
- **La familia `remove*` tiene que modificar el objeto que recibe.** En el `003` y en el bloque `010`–`018` el test llama a algo como `removeNumbersLargerThan(10, obj)` y después inspecciona el propio `obj`. Construir una copia limpia y devolverla, dejando el original intacto, suspende la suite.
- **`002-addProperty` necesita las dos cosas.** Un test comprueba que `myObj.isOld` pasó a `true` tras la llamada; otro comprueba que el objeto devuelto también lo lleva. Hay que mutar *y* devolver.
- **Cuidado con el orden de los parámetros.** Es `removeNumbersLargerThan(num, obj)`: primero el número y después el objeto. Varios ejercicios de ese bloque siguen el mismo orden.
- **El nombre de la carpeta no siempre es el de la función.** `023-getElementsLessThanOneHundredAtProperty` declara `getElementsLessThan100AtProperty`, y `024-getElementsGreaterThanTenAtProperty` declara `getElementsGreaterThan10AtProperty`. Copia siempre la firma que ya está en `app.ts`.
- **Nunca renombres ni envuelvas la función dada.** `rewire(...).__get__('nombre')` la busca por ese identificador exacto. Si la renombras o la escondes dentro de otra función, el primer test falla con `undefined`.
- **Las entradas vacías o de otro tipo tienen respuesta definida.** En `031` y `032`, si la propiedad contiene un array vacío, no es un array o directamente no existe, el resultado esperado es un array vacío `[]`, no `0` ni `undefined`.
- **`054` comprueba la identidad del objeto, no solo los valores.** La suite verifica `expect(renamed).not.toBe(original)` y que `original.title` siga siendo `'Old'`. Usa el operador de propagación y no asignes nunca a `book.title`.
- **No escribas a mano los datos de ejemplo.** El `045` lo avisa de forma explícita, y ejercicios como `010`, `036` o `048` ejecutan un segundo juego de datos justo para pillar ese atajo.
- **Deja el `export {};` del final de `app.ts`.** Esa línea es la que convierte cada ejercicio en un módulo; no hay motivo para borrarla.

## ❓ Preguntas frecuentes

### ¿Necesito saber JavaScript antes de empezar?

Sí. El paquete es de nivel intermedio y da por hecho que ya sabes escribir bucles, condicionales y métodos de array. Lo que enseña es la capa de TypeScript que va encima: interfaces, propiedades opcionales, firmas de índice y tipado estricto aplicado a datos de objeto.

### ¿Dónde escribo mi código, en `app.ts` o en `app.js`?

Siempre en `app.ts`. El plugin de LearnPack da prioridad al código fuente TypeScript y regenera `app.js` a partir de él en cada ejecución, así que todo lo que escribas en `app.js` se destruye en cuanto pulsas Test.

### ¿Por qué fallan los tests si la consola muestra el resultado correcto?

Casi siempre por la regla de devolver en lugar de imprimir, o porque un ejercicio `remove*` espera que modifiques el objeto recibido en vez de devolver uno nuevo. Abre el `test.js` del ejercicio y lee la comprobación que falla: te dice exactamente qué valor está mirando.

### ¿Tengo que instalar algo para empezar?

No. Abre el repositorio en GitHub Codespaces o en Gitpod y el entorno instala por ti LearnPack, Jest y el plugin de TypeScript. La instalación local solo hace falta si prefieres trabajar en tu propio editor.

### ¿Vienen las soluciones incluidas?

Cada una de las 55 carpetas de ejercicio contiene además un archivo de referencia `solution.hide.js` escrito en JavaScript plano. Úsalo después de haberlo intentado en serio: leer la solución primero es la forma más rápida de no aprender nada.

### ¿Cuesta algo y quién está detrás de estos ejercicios?

El repositorio es público en GitHub y los ejercicios se ejecutan en tu propio entorno, así que abrirlos no tiene coste. Los mantienen colaboradores de 4Geeks Academy y forman parte de una serie de TypeScript que cubre también arrays y funciones.

<!-- hide -->

## 📝 Tutoriales relacionados

- [Fundamentos de TypeScript con Práctica para Desarrolladores JavaScript](https://4geeks.com/es/interactive-exercise/fundamentos-de-typescript-con-practica-para-desarr)
- [Ejercicios de arrays y loops de Javascript interactivos](https://4geeks.com/es/interactive-exercise/javascript-array-loops-exercises-es)
- [Tutorial para Practicar Funciones de Javascript](https://4geeks.com/es/interactive-exercise/javascript-functions-exercises-tutorial-es)
- [Domina Javascript Practicando](https://4geeks.com/es/interactive-exercise/master-javascript-exercises-es)
- [Programación Orientada a Objetos en Javascript](https://4geeks.com/es/interactive-exercise/object-oriented-programing-in-javascript-es)

## 🚀 Cómo empezar

El camino más rápido es un entorno en la nube: sin instalar nada y con todo preconfigurado.

- [Abrir en GitHub Codespaces](https://codespaces.new/4GeeksAcademy/master-typescript-objects-exercises)
- [Abrir en Gitpod](https://gitpod.io#https://github.com/4GeeksAcademy/master-typescript-objects-exercises)

Cuando el entorno esté listo, ejecuta `learnpack start`, lee la página `00-Welcome` y avanza por los ejercicios con los botones **Run** y **Test**.

## 💻 Instalación local

Necesitas tener Node.js instalado (el contenedor de desarrollo usa Node 22). Después ejecuta, en este orden:

```bash
# 1. Clona el repositorio y entra en la carpeta
git clone https://github.com/4GeeksAcademy/master-typescript-objects-exercises.git
cd master-typescript-objects-exercises

# 2. Instala LearnPack y Jest de forma global
npm i @learnpack/learnpack@5.0.348 -g
npm i jest@29.7.0 jest-environment-jsdom@29.7.0 -g

# 3. Instala el plugin de TypeScript incluido en este repositorio
learnpack plugins:install file:$(pwd)/learnpack-typescript-plugin

# 4. Arranca los ejercicios
learnpack start
```

Para comprobar los tipos de todos los ejercicios de una vez, sin abrir la interfaz, ejecuta `npm run typecheck`.

## 📚 Cómo están organizados los ejercicios

El directorio `exercises/` contiene 56 carpetas: `00-Welcome` y de `001` a `055` en dificultad ascendente. Cada carpeta corregida tiene siempre exactamente los mismos seis archivos:

- `app.ts`, el archivo oficial del estudiante, entregado como plantilla con la firma ya declarada y un comentario `// your code here`
- `app.js`, el punto de entrada de ejecución que el plugin regenera a partir de `app.ts`
- `test.js`, la suite de Jest que corrige el ejercicio
- `README.md` y `README.es.md`, el enunciado en inglés y en español
- `solution.hide.js`, una solución de referencia

El `tsconfig.json` de la raíz comprueba los tipos de todos los archivos `exercises/**/*.ts` con `strict: true` y `noEmit: true`, apuntando a `ES2019` y a módulos `CommonJS`. Los scripts de mantenimiento del repositorio (`audit:signatures`, `regenerate:app-ts`, `transpile:all`) están en `scripts/`.

## 🤝 Colaboradores

Creado por [@ehiber](https://github.com/ehiber) y [otros colaboradores](https://github.com/4GeeksAcademy/master-typescript-objects-exercises/graphs/contributors) de [4Geeks Academy](https://4geeksacademy.com/). La autoría de los bloques de ejercicios originales está recogida en [CHANGELOG.md](https://github.com/4GeeksAcademy/master-typescript-objects-exercises/blob/HEAD/CHANGELOG.md).

Construido sobre [LearnPack](https://github.com/learnpack/learnpack), el motor que hace posibles estos tutoriales interactivos. ¿Has encontrado una errata, un test roto o un enunciado confuso? Abre un issue o un pull request contra `main`.

<!-- endhide -->
