# NutriAssist, an AI assistant for nutritionists

[نسخه‌ی فارسی](README_FA.md)

NutriAssist helps a nutritionist prepare meal plans faster while keeping every decision in their hands. It is a Persian, right-to-left web app that I am building. It is still in development.

![A draft meal plan with its energy target](screenshots/en-3-plan.png)

## The problem

A nutritionist copies numbers from a body composition sheet, calculates energy needs, builds a plan around allergies and rewrites it after each visit. The work repeats, and a small mistake matters.

## How it works

1. **Read the sheet.** AI reads the body composition sheet. The nutritionist compares each value with the original.
2. **Calculate with code.** Energy, nutrients and portion weights come from tested code, not from the language model.
3. **Filter allergies.** Code removes foods that contain the patient's allergens before a plan is drafted.
4. **Edit and approve.** The nutritionist changes portions or swaps foods. The patient sees only the approved version.

| Checking a value that was read wrongly | Swapping a food with allergens left out |
|---|---|
| ![Body sheet review](screenshots/en-2-sheet.png) | ![Food swap](screenshots/en-5-swap.png) |

![The patient view on a phone](screenshots/en-8-patient.png)

## About the demo

The demo is available on request; you can reach me through [my GitHub profile](https://github.com/eli-tak). It runs in the browser, in Persian and English. The patients are made up, and the AI answers and the first draft of each plan were prepared in advance. When you change a portion, the page updates the totals. Its plans are samples, not medical advice. Food values come from [USDA FoodData Central](https://fdc.nal.usda.gov/).

## Technology

Python, FastAPI, PostgreSQL, and AI models that run locally, so patient data does not go to an outside AI service.

## Source code

This repository introduces the project. The source code is private.

© 2026 Elham ([@eli-tak](https://github.com/eli-tak)). All rights reserved.
