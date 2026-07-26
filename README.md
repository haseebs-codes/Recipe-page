# Frontend Mentor - Recipe page solution

This is a solution to the [Recipe page challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/recipe-page-KiTsR8QQKm). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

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

**Note: Delete this note and update the table of contents based on what sections you keep.**

## Overview

### Screenshot

![Screenshot](assets/images/127.0.0.1_5500_index.html.png)

### Links

- Solution URL: [solution site](https://github.com/haseebs-codes/Recipe-page)
- Live Site URL: [live site](https://haseebs-codes.github.io/Recipe-page/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- CSS Grid
- Mobile-first workflow


### What I learned

This project taught me alot, it taught me how to edit the list and what works with them and what doesnt, it taught me how to use the ::marker sudo class or element, it taught me how to build webpages that are responsive, it taught me how to structure design.

```css
ul{
  list-style-type: none;
  padding: 0;
}
ul li::before{
  content: '• ';
  padding-right: var(--spacing-md);
  padding-left: var(--spacing-sm);
  color: var(--dark-raspberry);
  font-weight: 700;
}
```


### Continued development

I will be diving deeply on how to use the ::before, ::after and ::marker sudo class or element



### Useful resources

- [How to Structure Your Code](https://dev.to/hasansarwer/how-to-structure-design-tokens-for-light-and-dark-mode-11b2) - This articale helped me design and structure my css code and make it easier to read and understand 

### AI Collaboration

For this project I used Claude Code to help me with numeriuos problems like which element to choose for the nutrition table, as I was deciding between using table or a paragraph with hr element underneath or how to add padding or margin after or before the list marker.


## Author

- Frontend Mentor - [@haseebs-codes](https://www.frontendmentor.io/profile/haseebs-codes)
