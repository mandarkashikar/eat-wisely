# Eat Wisely

A menu scanner that flags allergen risks and suggests dishes you will like, based on your allergy and taste profile.

Built as a capstone for the [Agentic AI PM Certification](https://maven.com/mahesh-yadav/genaipm) (Cohort 11).

![Eat Wisely scanning a menu and showing picks for a profile](docs/demo.gif)

## The problem

Eating out with allergies and strong food preferences means reading long menus and guessing at hidden ingredients. A missed ingredient, like fish sauce in a Thai dish or peanuts in satay, can ruin a meal or cause a reaction.

## How it works

1. You set a profile: hard allergens, items to avoid, and flavors you like.
2. You give it a menu by uploading a text file, pasting a restaurant or Google Maps link, pasting raw text, or using a sample.
3. A local Ollama model (`llama3.2`) reads the menu and scores each dish against your profile.
4. A deterministic safety check in `lib/safety.ts` filters out dishes where the menu text or the model identifies a hard allergen. It can't catch ingredients the menu doesn't mention.
5. It returns a few options: dishes that work as-is, and dishes that work with a kitchen substitution, each with a short script you can show your server.

## Key product decisions

- **Safety is code, not the model.** Hard-allergen filtering runs in deterministic code, not the LLM. The code filters out dishes where the menu text or the model identifies a hard allergen. It can't catch ingredients the menu doesn't mention.
- **Local model by default.** It runs on local Ollama, so menus stay on your machine and there are no API fees.
- **Suggest, do not just filter.** Beyond removing unsafe dishes, it suggests the closest matches to your taste, including cross-cuisine alternatives.

## Run it locally

1. Start Ollama with the model:
   ```bash
   ollama run llama3.2
   ```
2. Copy the environment file:
   ```bash
   cp .env.example .env.local
   ```
   Defaults:
   ```env
   OLLAMA_BASE_URL=http://127.0.0.1:11434
   OLLAMA_MODEL=llama3.2
   ```
3. Run the app:
   ```bash
   npm install
   npm run dev
   ```
   Open http://localhost:3000.
4. Run the tests:
   ```bash
   npm test
   ```

## Status and limits

- This is a prototype built for a certification, not a production app.
- The code filters out dishes where the menu text or the model identifies a hard allergen. It can't catch ingredients the menu doesn't mention.
- The safety test (hard allergens on the menu fixtures) passes. One eval test, avoid-item recall, is a known gap: the softer "avoid" matching does not yet hit the target and is marked as skipped with a note in the test file.
- Menu reading depends on a local model and on the menu text being accurate. It can miss or misread an ingredient.
- **Not a substitute for asking the restaurant about allergens.** Always confirm with the kitchen before you order.
- Stack: Next.js, React, TypeScript, Tailwind CSS, local Ollama (`llama3.2`), Vitest for tests.
