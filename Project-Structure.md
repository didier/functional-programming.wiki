# Folder Structure

In this project, I'll be aiming towards a clean and organised project setup. As of writing this, the folder structure is as follows:
```sh.
.
├── clean-up/
│   ├── cars.js
│   ├── pets.js
│   └── substance.js
└── src/
    ├── assets/
    ├── css/
    ├── d3/
    │   ├── data/
    │   ├── index.html
    │   └── index.ts
    ├── face/
    │   ├── app.ts
    │   ├── constants.ts
    │   └── index.html
    ├── js/
    │   ├── modules/
    │   │   ├── interfaces.ts
    │   │   └── utils.ts
    │   └── markdown.ts
    └── index.html
```
Ideally, I want to modify this structure so the `modules` folder is at the root of the `src` folder, and remove the js folder (apart from its contents) entirely.

## Tools
This repository uses TypeScript and JSDoc to document and type-check the code. This is a conscious decision, as I want to keep my code as neat and as readable as possible. I also want to challenge myself to learn TypeScript.