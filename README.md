<!-- hide -->
<div align="center">

# Master TypeScript: Objects

![Certified by 4Geeks Academy](https://img.shields.io/badge/certified%20by-4Geeks%20Academy-2563eb?style=flat-square)
![Auto-graded with LearnPack](https://img.shields.io/badge/auto--graded-LearnPack-2563eb?style=flat-square)
[![Open in Codespaces](https://img.shields.io/badge/open%20in-Codespaces-fb5a1f?style=flat-square)](https://codespaces.new/4GeeksAcademy/master-typescript-objects-exercises)

</div>

_These instructions are also available in [Español](https://github.com/4GeeksAcademy/master-typescript-objects-exercises/blob/HEAD/README.es.md) :es:_

<!-- endhide -->

**Master TypeScript: Objects** is an interactive, auto-graded exercise pack with **55 TypeScript challenges** (folders `001` to `055`) plus a welcome guide. You write your answer inside `app.ts`, LearnPack transpiles it and runs **354 automated Jest tests** against it. Topics range from reading and deleting properties to interfaces, optional fields, nested inventories and pass-by-value versus pass-by-reference. Difficulty is intermediate, and every statement ships in English and Spanish.

<!-- hide -->

## 📋 About this tutorial

- **Difficulty:** intermediate (`INTERMEDIATE` in `learn.json`)
- **Exercises:** 55 graded exercises plus one `00-Welcome` orientation page
- **Automatic tests:** 354 Jest test cases in total, between 3 and 18 per exercise
- **Technologies:** TypeScript 5.9 in `strict` mode, Node.js, Jest 29.7.0, LearnPack
- **Grading mode:** `isolated` — each exercise is tested on its own
- **Languages:** English and Spanish (`README.md` and `README.es.md` in every folder)
- **Runs on:** GitHub Codespaces, Gitpod or your own machine

<!-- endhide -->

## 🎯 What will you learn?

The pack is built around one idea: in TypeScript, an object is not just a bag of keys, it is a **shape you declare in advance**. These 55 exercises make you practice that shape from every angle.

- Reading, adding and deleting properties with bracket notation, `for...in` and `delete`
- Declaring and consuming `interface` types — 10 exercises hand you a ready-made interface (`Person`, `CustomerData`, `Shoe`, `InventoryItem`, `UserProfile`, `Profile`, `Book`, `ComparisonResult`) and expect your function to honour it
- Optional properties (`nickname?: string`) and safe fallbacks with `??`
- Dictionary types and index signatures such as `Record<string, unknown>` and `{ [key: string]: { visits: number } }`
- Working with arrays that live *inside* objects: filtering, averaging, squaring, finding the largest and smallest value
- Converting between shapes in both directions — array to object and object to array of pairs
- Nested data: an inventory of designers, each with a list of shoes, flattened into a matrix
- Mutation versus immutability, and why `{ ...book, title: newTitle }` is not the same as `book.title = newTitle`
- Pass by value for primitives versus pass by reference for objects
- Reading compiler output: your `app.ts` is compiled before every run, so a file that does not compile stops the tests before they start

## 👀 What will you build?

Every exercise is a small function (or a class) that you write from scratch inside `app.ts`. This is what the 55 exercises actually ask for:

- **`001`–`005` — property basics.** `getProperty`, `addProperty`, `removeProperty`, `addFullNameProperty` (build a `fullName` out of two existing keys) and `addObjectProperty` (nest one object inside another).
- **`006`–`008` — booleans from an interface.** Given a `Person { age: number }`, decide whether the person can drive (16), vote (18) or drink (21) in the United States.
- **`009`–`018` — add an array, then clean up.** `009` attaches an array to a key; `010`–`013` and `015`–`018` strip properties out of an object (numbers above or below a limit, strings longer than *n* characters, even values, odd values, arrays, numbers, strings); and `014` counts how many keys the object has.
- **`019`–`035` — arrays stored inside a property.** First, nth and last element; all but the last; the element at a given index; values equal to 10, below 100 or above 10; odd-length and even-length words; odd and even numbers; squared values; the average; the product of every element; smallest and largest.
- **`036`–`038` — picking and counting.** `select` returns a new *object* keeping only the keys present in both a given array and a given object; `getSumOfAllElementsAtProperty` adds up every element of an array stored under a key; `countAllCharacters('banana')` returns `{ b: 1, a: 3, n: 2 }`.
- **`039`–`044` — shape conversion.** Three array-to-object transformations (`transformFirstAndLast`, `fromListToObject`, `transformEmployeeData`) and three object-to-array ones (`getAllKeys`, `listAllValues`, `convertObjectToList`, which returns `[['name', 'Holly'], ['age', 35]]`).
- **`045` — `greetCustomer`.** Read a lookup object of restaurant customers and return a different greeting for a first-timer, a one-visit customer and a returning one.
- **`046` — `PhoneNumberFormatter`.** A class skeleton with six methods (`render`, `getAreaCode`, `getExchangeCode`, `getLineNumber`, `parenthesize`, `slice`) that must turn `[6,5,0,8,3,5,9,1,7,2]` into `"(650) 835-9172"`. Leaving methods unused defeats the point.
- **`047` — `findLongestPalindrome`.** In `"My dad is a racecar athlete"` the answer is `"a racecar a"`: spaces count, case does not, and ties are broken by the last match. The suite also looks up the helpers `reverseString` and `isPalindrome` by name, so all three functions have to exist.
- **`048`–`051` — Fashion Inventory.** A four-part project over nested designer/shoe data: flatten the whole catalog into a matrix (`048`), compute the average price per designer (`049`), keep only the shoes whose name contains `black` (`050`), and locate the word `lace` inside each shoe name with its index (`051`).
- **`052`–`055` — the TypeScript finale.** Build an object that satisfies a `UserProfile` interface, resolve an optional `nickname`, rename a book **without touching the original object**, and return a `ComparisonResult` that proves whether a copy shares the same reference as its source.

## 🎓 What do you need before starting?

- Comfort with JavaScript basics: variables, `if`, loops, functions and array methods such as `map`, `filter` and `reduce`. The pack is rated intermediate and does not teach syntax from zero.
- Familiarity with object literals and dot/bracket notation. If `obj['key']` looks unfamiliar, start with an introductory JavaScript pack first.
- A GitHub account if you want the one-click Codespaces or Gitpod environment. Nothing else is installed on your computer in that case.
- For a local run: Node.js (the dev container uses Node 22), plus LearnPack and Jest installed globally.
- No previous TypeScript experience is strictly required, but knowing what a type annotation looks like helps: the repository's `tsconfig.json` runs in `strict` mode, so `npm run typecheck` and your editor will flag loose types.

## ✅ How does the automatic grading work?

Grading is real, not a checklist. Each of the 55 exercises has a `test.js` file with a Jest suite, 354 test cases in total, and the loop looks like this:

1. You edit `app.ts`, the only file you are meant to touch.
2. When you press **Run** or **Test**, the bundled LearnPack TypeScript plugin compiles your file with the TypeScript compiler API and writes the result to `app.js`. If your file does not compile you get a compilation message with file, line and `TS` error code instead of a test report.
3. Jest then loads `app.js` with `rewire` and pulls your function out by its exact name, so the identifier you declare has to match the one the test asks for.
4. Each test runs against a fresh input, and many exercises include a second data set so hardcoded answers fail. Exercise `046` alone runs 18 separate tests.

This is a real fragment of the grader for exercise `052`:

```js
const buildUserProfile = rewire('./app.js').__get__('buildUserProfile');
expect(buildUserProfile('Sam', 18)).toEqual({ name: 'Sam', age: 18, isAdult: true });
```

The exercise passes only when every test in its file is green. A GitHub Actions workflow also runs `learnpack audit` on every push to `main`, so broken exercises are caught upstream.

> 💡 `app.js` is overwritten from `app.ts` every single time you run the tests. If you write your solution in `app.js`, it will be silently erased.

## 💡 What mistakes should you avoid?

These come from the actual test files in the repository, not from guesswork.

- **Returning is not the same as printing.** Every `get*` exercise checks the return value: `expect(getProperty(person, 'name')).toEqual('Alex')`. A `console.log` inside your function passes zero tests.
- **The `remove*` family must mutate the object it receives.** In `003` and in the `010`–`018` block, the test calls something like `removeNumbersLargerThan(10, obj)` and then inspects `obj` itself. Building and returning a clean copy while leaving the original untouched fails the suite.
- **`002-addProperty` needs both behaviours.** One test checks that `myObj.isOld` became `true` after the call; another checks that the returned object also carries it. Mutate *and* return.
- **Watch the argument order.** It is `removeNumbersLargerThan(num, obj)` — the number first, the object second. Several exercises in this block follow the same order.
- **The folder name is not always the function name.** `023-getElementsLessThanOneHundredAtProperty` declares `getElementsLessThan100AtProperty`, and `024-getElementsGreaterThanTenAtProperty` declares `getElementsGreaterThan10AtProperty`. Copy the signature that is already in `app.ts`.
- **Never rename or wrap the given function.** `rewire(...).__get__('name')` looks the function up by that exact identifier. Rename it, or hide it inside another function, and the very first test fails with `undefined`.
- **Empty and wrong-type inputs have a defined answer.** In `031` and `032`, if the property holds an empty array, is not an array at all, or does not exist, the expected result is an empty array `[]` — not `0`, not `undefined`.
- **`054` checks object identity, not just values.** The suite verifies `expect(renamed).not.toBe(original)` and that `original.title` is still `'Old'`. Use the spread operator; never assign to `book.title`.
- **Do not hardcode the sample data.** `045` warns about it explicitly, and exercises such as `010`, `036` and `048` run a second, different data set precisely to catch it.
- **Leave `export {};` at the end of `app.ts`.** That line is what turns each exercise file into a module; there is no reason to delete it.

## ❓ Frequently asked questions

### Do I need to know JavaScript before starting?

Yes. The pack is rated intermediate and assumes you can already write loops, conditionals and array methods. What it teaches is the TypeScript layer on top: interfaces, optional properties, index signatures and strict typing applied to object data.

### Where do I write my code, in `app.ts` or in `app.js`?

Always in `app.ts`. The LearnPack plugin prioritises the TypeScript source and regenerates `app.js` from it on every run, so anything you type into `app.js` is destroyed the moment you press Test.

### Why do my tests fail when the console output looks correct?

Almost always because of the return-versus-print rule, or because a `remove*` exercise expects your function to modify the object it was given rather than return a new one. Open the exercise's `test.js` and read the failing check: it tells you exactly which value is inspected.

### Do I have to install anything to start?

No. Open the repository in GitHub Codespaces or Gitpod and the environment installs LearnPack, Jest and the TypeScript plugin for you. A local install is only needed if you prefer working in your own editor.

### Are solutions included?

Each of the 55 exercise folders also contains a `solution.hide.js` reference file written in plain JavaScript. Use it after you have made a genuine attempt — reading a solution first is the fastest way to learn nothing.

### Is there a cost, and who is behind these exercises?

The repository is public on GitHub and the exercises run in your own environment, so nothing is charged to open them. They are maintained by contributors at 4Geeks Academy as part of a TypeScript series that also covers arrays and functions.

<!-- hide -->

## 📝 Related tutorials

- [Fundamentals of TypeScript with Practice for JavaScript Developers](https://4geeks.com/en/interactive-exercise/fundamentals-of-typescript-with-practice-for-javas)
- [Learn Javascript Arrays and Loops Interactive](https://4geeks.com/en/interactive-exercise/javascript-array-loops-exercises)
- [Practice Javascript Functions Tutorial](https://4geeks.com/en/interactive-exercise/javascript-functions-exercises-tutorial)
- [Master Javascript Practicing](https://4geeks.com/en/interactive-exercise/master-javascript-exercises)
- [Object Oriented Programing In Javascript](https://4geeks.com/en/interactive-exercise/object-oriented-programing-in-javascript)

## 🚀 How to start

The fastest path is a cloud environment — no installation, everything preconfigured:

- [Open in GitHub Codespaces](https://codespaces.new/4GeeksAcademy/master-typescript-objects-exercises)
- [Open in Gitpod](https://gitpod.io#https://github.com/4GeeksAcademy/master-typescript-objects-exercises)

Once the environment is ready, run `learnpack start`, read the `00-Welcome` page, and work your way through the exercises with the **Run** and **Test** buttons.

## 💻 Local installation

You need Node.js installed (the dev container uses Node 22). Then run, in order:

```bash
# 1. Clone the repository and enter the folder
git clone https://github.com/4GeeksAcademy/master-typescript-objects-exercises.git
cd master-typescript-objects-exercises

# 2. Install LearnPack and Jest globally
npm i @learnpack/learnpack@5.0.348 -g
npm i jest@29.7.0 jest-environment-jsdom@29.7.0 -g

# 3. Install the TypeScript plugin bundled with this repository
learnpack plugins:install file:$(pwd)/learnpack-typescript-plugin

# 4. Start the exercises
learnpack start
```

To type-check every exercise at once without opening the interface, run `npm run typecheck`.

## 📚 How the exercises are organized

The `exercises/` directory holds 56 folders: `00-Welcome` plus `001` to `055` in ascending difficulty. Every graded folder contains exactly the same six files:

- `app.ts` — the official student file, shipped as a starter template with the signature already declared and a `// your code here` comment
- `app.js` — the runtime entry point regenerated by the plugin from `app.ts`
- `test.js` — the Jest suite that grades the exercise
- `README.md` and `README.es.md` — the statement in English and Spanish
- `solution.hide.js` — a reference solution

The root `tsconfig.json` type-checks every `exercises/**/*.ts` file with `strict: true` and `noEmit: true`, targeting `ES2019` and `CommonJS` modules. Repository maintenance scripts (`audit:signatures`, `regenerate:app-ts`, `transpile:all`) live under `scripts/`.

## 🤝 Contributors

Created by [@ehiber](https://github.com/ehiber) and [other contributors](https://github.com/4GeeksAcademy/master-typescript-objects-exercises/graphs/contributors) at [4Geeks Academy](https://4geeksacademy.com/). Authorship of the original exercise blocks is recorded in [CHANGELOG.md](https://github.com/4GeeksAcademy/master-typescript-objects-exercises/blob/HEAD/CHANGELOG.md).

Built on [LearnPack](https://github.com/learnpack/learnpack), the engine behind these interactive tutorials. Found a typo, a broken test or an unclear statement? Open an issue or a pull request against `main`.

<!-- endhide -->
