# Frontend Mentor - Product preview card component solution

This is a solution to the [Product preview card component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/product-preview-card-component-GO7UmttRfa). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- View the optimal layout depending on their device's screen size
- See hover and focus states for interactive elements

### Screenshot

![](./product-preview-card-component.jpg)

### Links

- Solution URL: [Solution URL](https://github.com/Alexandru736/product-preview-card-component)
- Live Site URL: [Live site URL](https://product-preview-card-alexandru.netlify.app/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- Mobile-first workflow
- Sass

**Note: These are just examples. Delete this note and replace the list above with your own choices**

### What I learned

It's interesting how you can rely on flex to handle splits between elements as it does in the example below:

```css
  picture { 
      flex: 1 1 50%;
  }

  .product-preview {
      flex: 1 1 50%;
  }
```

This splits evenly the two parts of the card when switching on the desktop version. 

Another thing I'm glad I tried out in this project is Sass. I love so much the way it nests all the classes together and makes the CSS code more readable.

### Continued development

I'm not familiar with what accessability means, what would a client expect to see for each interacting component so I'm aiming to do more researching on that. Also, I'm aware that working with layout is more complicated than I thought it would be, so I'm thinking of digging deeper into that subject.

### Useful resources

- [outline CSS property](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/outline) - This is a suggestion I received from AI to use for accessibility concerns.
- [flex basis](hhttps://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/flex-basis) - As one of the flex properties, this one helped me split the card in two exact parts in an elegant way. 

### AI Collaboration

I've used Cursor mostly, with a Claude Opus 5.5 model. It was really useful for me to spot the small improvements, those details that are pretty hard for humans to spot. Moreover, it provided me really good suggestions for deciding on solutions regarding layout and some CSS properties I didn't know before.

## Author

- Website - [Alex Ionita](https://github.com/Alexandru736)
- Frontend Mentor - [@Alexandru736](https://www.frontendmentor.io/profile/Alexandru736)
