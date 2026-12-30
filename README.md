# Smart Recipe

Web app that generates recipes with the OpenAI API. Describe the ingredients you have or a dish you want, and get a recipe with ingredients, tools and step-by-step instructions.

**Live site:** [smartrecipe.vercel.app](https://smartrecipe.vercel.app)

> [!NOTE]
> Built in 2023 with OpenAI's `text-davinci-003` model, which has since been retired. Recipe generation needs a move to a current model to work again.

## Features

- Generates a recipe from free text, plus optional time, equipment and dietary restrictions
- Suggests another similar recipe, excluding the ones already shown
- Keeps a history of generated recipes in the browser (`localStorage`)
- Available in English and Portuguese, including the generated recipes

## Tech stack

- Next.js 13 (Pages Router), React 18 and TypeScript
- Tailwind CSS
- React Hook Form and Zod
- next-translate
- OpenAI API, called from a Next.js API route so the key stays on the server

## Running locally

Create a `.env.local` file with your OpenAI key:

```bash
OPENAI_API_KEY=your-key
```

Then install and start the app:

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Project structure

```
locales/                    English and Portuguese texts
src/components/             UI components
src/pages/index.tsx         recipe form and results
src/pages/history.tsx       saved recipes
src/pages/api/recipes.ts    prompt and OpenAI request
```
