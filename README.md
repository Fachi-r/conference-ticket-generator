# Frontend Mentor - Conference ticket generator solution

This is a solution to the [Conference ticket generator challenge on Frontend
Mentor](https://www.frontendmentor.io/challenges/conference-ticket-generator-oq5gFIU12w).
Frontend Mentor challenges help you improve your coding skills by building
realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Useful resources](#useful-resources)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- Complete the form with their details
- Receive form validation messages if:
  - Any field is missed
  - The email address is not formatted correctly
  - The avatar upload is too big or the wrong image format
- Complete the form only using their keyboard
- Have inputs, form field hints, and error messages announced on their screen reader
- See the generated conference ticket when they successfully submit the form
- View the optimal layout for the interface depending on their device's screen size
- See hover and focus states for all interactive elements on the page

### Screenshot

![Solution Screenshot](./screenshot.png)

### Links

- Solution URL: [Frontend Mentor](https://www.frontendmentor.io/challenges/conference-ticket-generator-oq5gFIU12w?tab=report)
- Live Site URL: [Github Pages](https://fachi-r.github.io/conference-ticket-generator/)

## My process

### Built with

- [Svelte 5](https://svelte.dev/) - JS library
- Semantic HTML5 markup
- CSS custom properties
- Mobile-first workflow
- [Fluid Typography](https://utopia.fyi/)

### What I learned

Single configuration for the repeatable text inputs.

```ts
type TextFieldKey = keyof typeof form;

const textFields: Array<{
    key: TextFieldKey;
    id: string;
    label: string;
    type: "text" | "email";
    placeholder?: string;
  }> = [{...}]
```

This combined with Svelte's `#each` block made it easier to add and replace form
attributes in a single place:

```svelte
{#each textFields as field (field.key)}
  {const error = $derived(errors[field.key])}
  {const errorId = $derived(`${field.id}-error`)}

  <label for={field.id}>{field.label}</label>
  <input
    bind:value={form[field.key]}
    id={field.id}
    type={field.type}
    placeholder={field.placeholder}
    aria-invalid={error ? "true" : undefined}
    aria-describedby={error ? errorId : undefined}
    class={{ "error-input": error }}
  />
  {#if error}
    <small id={errorId} class="error" role="alert">
      {error}
    </small>
  {/if}
{/each}
```

### Useful resources

- [Fluid Typography Calculator](https://utopia.fyi) - This helped me for fluid
typography using clamps in css instead of relying on hard-coded breakpoint
reason. I really liked this pattern and will use it going forward.

- [MDN Docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/input/file#examples) - This is an amazing article which helped me finally
understand how to handle image previews using the input value.
I'd recommend it to anyone still learning this concept.

### AI Collaboration

Used Google Gemini for researching unfamiliar topics like accessibility tags
and image input styling using hidden inputs.
Other use cases were cleaning up already-written code to make it more readable
for final submission.
All critical architectural and design decisions were made manually for the
sake of the challenge

## Author

- Frontend Mentor - [_@Fachi-r_](https://www.frontendmentor.io/profile/Fachi-r)
- Twitter - [_@\_fachi\_0_](https://x.com/_fachi_0)
- Github - [_@Fachi-r_](https://github.com/Fachi-r)
