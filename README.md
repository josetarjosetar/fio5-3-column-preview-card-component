# Frontend Mentor - 3-column preview card component solution

This is a solution to the [3-column preview card component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/3column-preview-card-component-pH92eAR2-). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Frontend Mentor - 3-column preview card component solution](#frontend-mentor---3-column-preview-card-component-solution)
  - [Table of contents](#table-of-contents)
  - [Overview](#overview)
    - [The challenge](#the-challenge)
    - [Screenshot](#screenshot)
    - [Links](#links)
  - [My process](#my-process)
    - [Built with](#built-with)
    - [What I learned](#what-i-learned)
    - [Continued development](#continued-development)
    - [Useful resources](#useful-resources)
  - [Author](#author)

## Overview

### The challenge

Users should be able to:

- View the optimal layout depending on their device's screen size
- See hover states for interactive elements

### Screenshot

![](./screenshot.png)

### Links

- Solution URL: [Solution URL](https://github.com/josetarjosetar/fio5-3-column-preview-card-component)
- Live Site URL: [Live site URL](https://josetarjosetar.github.io/fio5-3-column-preview-card-component/)

## My process

### Built with

- CSS custom properties
- Flexbox
- Mobile-first workflow

### What I learned

I learned two things. First, I learned how to apply a mobile first workflow and port to desktop. The second thing that I learned is a quirk on how to set a property of a CSS selector to min(fit-content, 100%)

An example of the second thing:

```css
.some-selector-wish {
  /* Doesn't work */
  height: min(100%, fit-content);
}

.some-selector-actual-css {
  /* .... */
  height: fit-content;
  min-height: 100%;
  /* .... */
}
```

### Continued development

I'd like to continue working on responsive sites, that is using a mobile-first workflow and then creating a layout for desktop.

### Useful resources

- [Stackoverflow example](https://stackoverflow.com/questions/72188429/whats-the-equivalent-of-width-max100-fit-content) - I learned about the trick about the second thing that I learned here

## Author

- Frontend Mentor - [@josetarjosetar](https://www.frontendmentor.io/profile/josetarjosetar)
