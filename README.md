# Assignment 14 - TypeScript OOP (Simple Notes Management System)

## Files

| File | What it is |
|---|---|
| `assignment14.ts` | Part A - the full TypeScript solution (all 7 requirements + demo) |
| `uml-class-diagram.png` | Part B - the UML class diagram with the four relationships labelled |
| `tsconfig.json` | compiler settings (ES2020, strict, output to `dist/`) |

## How to run

```bash
npm install
npm run build     # tsc -p tsconfig.json
npm start         # node dist/assignment14.js
```

Or straight from the TypeScript source:

```bash
npm run dev       # ts-node assignment14.ts
```

The project compiles with `strict: true` and no errors. `assignment14.ts` starts with `export {}` so the file is treated as a module; that keeps our `Storage` class from clashing with the built-in DOM `Storage` type while still using the name the assignment asks for.

## Project structure

```
.
├── assignment14.ts          # Part A - all the classes + demo
├── uml-class-diagram.png    # Part B - the UML class diagram
├── tsconfig.json
├── package.json
├── README.md
└── .gitignore
```

## Classes

- **User** - base class. `id`, `name`, `email`, `password`, `phone`, `age`.
  Access modifiers: `id`/`password`/`age` are `private`, `name` is `protected`, `email`/`phone` are `public`.
  `age` is validated through a setter and must be between 18 and 60. `displayInfo()` prints the user.
- **Admin extends User** - adds `manageNotes(note)`.
- **Note** - `id`, `title`, `content`, and `author` (a `User`). `preview()` returns the first 30 characters.
- **NoteBook** - holds a collection of `Note` objects with `addNote()`, `removeNote()`, `getNotes()`.
- **Storage&lt;T&gt;** - generic container with `addItem()`, `removeItem()`, `getAllItems()`.

## Relationships

| Relationship | Between | How it is implemented |
|---|---|---|
| **Inheritance** | `Admin` -> `User` | `class Admin extends User` |
| **Composition** | `NoteBook` -> `Note` | `NoteBook` owns a `Note[]`; notes are created and destroyed with the notebook |
| **Aggregation** | `User` -> `NoteBook` | `User` keeps a `NoteBook[]` passed in from outside, so notebooks exist independently of the user |
| **Association** | `Note` -> `User` | each `Note` holds a reference to its author (`author: User`) |

## Notes

- `User` references `NoteBook` only as a type inside methods, so declaration order does not matter at runtime.
- The demo at the bottom of `assignment14.ts` creates a user, an admin, two notes, a notebook, and two generic storages, then prints everything and shows the age validation rejecting 70.
