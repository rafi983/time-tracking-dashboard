# Frontend Mentor - Time tracking dashboard solution

This is a solution to the [Time tracking dashboard challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/time-tracking-dashboard-UIQ7167Jw). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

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
- [Author](#author)
- [Acknowledgments](#acknowledgments)

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the site depending on their device's screen size
- See hover states for all interactive elements on the page
- Switch between viewing Daily, Weekly, and Monthly stats

### Screenshot

![](./preview.jpg)

### Links

- Solution URL: [View Solution](#)
- Live Site URL: [View Live Site](#)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- CSS Grid
- Mobile-first workflow
- [Vue.js 3](https://vuejs.org/) - JavaScript Framework
- [Vue CLI](https://cli.vuejs.org/) - Project scaffolding

### What I learned

Throughout this project, I strengthened my ability to build grid layouts and component-based architectures using **Vue 3**. One of the main challenges was importing external local JSON data and mapping it elegantly to multiple Vue components. 

Here's a snippet demonstrating how the dynamic dynamic styles and layouts were generated via Vue's compute bindings for the varying time frames:

```vue
<script>
export default {
  computed: {
    slug() {
      // Maps card items to their specific background variations
      return this.item.title.toLowerCase().replace(' ', '-');
    },
    currentTime() {
      return this.item.timeframes[this.timeframe].current;
    }
  }
}
</script>
```

### Continued development

Going forward, I'd like to dive deeper into Vue ecosystem updates, specifically utilizing Vue's Composition API for managing local component states, along with more advanced CSS Grid animations.

### Useful resources

- [Vue 3 Documentation](https://v3.vuejs.org/) - Extremely helpful for refreshing how basic prop drilling and event handling works in typical Option API format.
- [CSS Grid Guide on CSS-Tricks](https://css-tricks.com/snippets/css/complete-guide-grid/) - Best resource to quickly recall grid properties for the dashboard layout.



## Author

- Website - [Rafi Zaman](https://rafizaman.com)
- Frontend Mentor - [@rafi983](https://www.frontendmentor.io/profile/rafi983)

## Project Setup Instructions (If cloning locally)

```bash
# install dependencies
npm install

# serve with hot reload at localhost:8080
npm run serve

# build for production with minification
npm run build
```
