---
name: grill-questionnaire
description: Turn the current grilling frontier into a local HTML form you can answer in one sitting.
disable-model-invocation: true
argument-hint: "A plan or decision to settle in a batch"
---

Make a **local decision form** for a user who wants to settle the questions they can answer now without waiting for chat turns.

This is an alternative delivery surface for the current **frontier**, not a replacement for `grilling`. The frontier is every decision whose prerequisites are already settled. Later decisions stay out of the form until the answers that unlock them exist.

## Build the frontier

1. Read the conversation and the available project material. Find facts yourself before asking the user about them.
2. Build a design tree. Include only decisions that are currently answerable by this user. If the topic has not been explored yet, begin with the root decisions and leave their dependent questions for a later form or a `grilling` round.
3. For every question, give two to five real choices and one recommended option. Each choice must be mutually exclusive. Put comparisons that need prose in the option detail, not in a compound question.

## Create the form

1. Read [the HTML template](assets/questionnaire.template.html).
2. Create `grill-questionnaire-<slug>.html` in the working directory. Replace `__QUESTIONNAIRE_JSON__` with JSON using this shape:

   ```json
   {
     "title": "Authentication decisions",
     "purpose": "Settle the choices needed before implementation.",
     "exportFilename": "grill-questionnaire-authentication-answers.md",
     "questions": [
       {
         "id": "auth-provider",
         "title": "Which authentication provider should we use?",
         "why": "It changes account management and session boundaries.",
         "recommended": "managed",
         "options": [
           { "id": "managed", "label": "Managed provider", "detail": "Fastest route for the current product." },
           { "id": "self-hosted", "label": "Self-hosted", "detail": "More control, more operations work." }
         ]
       }
     ]
   }
   ```

   Escape `<`, `>` and `&` in the JSON before inserting it into the script element. Keep the template's local-only CSS and JavaScript intact.
3. Report the HTML path. Tell the user to make their selections, download the Markdown answers, and attach that file or give its path in the next message.

## Boundaries

- The page runs from `file://` and must not load remote scripts, fonts, analytics, or send any answers over the network.
- Do not turn facts the agent can inspect into questions.
- Do not pre-plan a complete dependent decision tree. A new answer can change what becomes relevant next.
- Do not use this to question a third party. For knowledge held by someone else, use `to-questionnaire`.

## Completion

The step is complete when the HTML file exists, every question reflects a currently answerable decision, and its download button produces a readable Markdown answer file.
