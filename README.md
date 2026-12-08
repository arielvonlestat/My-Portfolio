# Joshua Martin - Personal Portfolio Project

A personal portfolio showcasing my projects, skills, and development journey. --Version 1.1.0--

## Table of contents

- [Overview](#overview)
- [Links](#links)
- [Screenshots](#screenshots)
- [Built With](#built-with)
- [Deployment & Domain](#deployment)
- [Features](#features)
- [Accessibility](#accessibility)
- [What I Learned](#what-i-learned)
- [Future Improvements](#future-improvements)
- [Author](#author)
- [Changelog](#changelog)
  - [Version 1.1.0](#version-110---2026-12-08)

## Overview

This website is my personal portfolio. It is intended to showcase my abilities as a Frontend Developer. I plan to continue updating the portfolio as I learn and grow. This is Version 1.1.0.

### Links

- Github URL: https://github.com/arielvonlestat/My-Portfolio

- Live Site URL: https://thejnmchronicles.dev/

### Screenshots

![Homepage Desktop](Assets/Images/portfoliohomepagedesktop.png)

![Homepage Mobile](Assets/Images/portfoliohomepagemobile.png)

![Skills Desktop](Assets/Images/portfolioskillsdesktop.png)

![Projects Desktop](Assets/Images/portfolioprojectsdesktop.png)

### Built with

- Semantic HTML5
- CSS3
- Flexbox
- CSS Grid
- Vanilla JavaScript
- Responsive Web Design
- Git & Github
- Github Pages

### Deployment

- Github Pages Deployment
- Custom Domain Configuration
- DNS Management (Porkbun)
- Web Analytics (Cloudflare Web Analytics)

### Features

- <ins>**Responsive Design**</ins>: Adapts to desktop, tablet, and mobile devices.
- <ins>**Interactive Navigation**</ins>: custom navigation cards that preview inner content upon hover at desktop and touch screen interactions on supported tablets. These interactions include allowing the user to click and read the previews, then having an additional popup that lets the user know they can touch again to continue.
- <ins>**Multi-Page Layout**</ins>: Dedicated HTML pages for all four sections: About, Projects, Skills, and Contact.
- <ins>**Accessibility Focused Design**</ins>: Semantic HTML, accessible navigation, screen reader functionality, and carefully considered color contrast.
- <ins>**Contact & Social Links**</ins>: Direct links to GitHub, LinkedIn, Frontend Mentor, & email.

### Accessibility

Accessibility as a whole has always been important to me. I want anyone and everyone to be able to use my website. It is with this in mind that I did the following:

- Used semantic HTML such as `<main>` and `<nav>` to more directly communicate the intent behind the elements.
- Labeled all images with proper alt information which included that the link opens up a new tab.
- Verified that any information that may be confusing (such as my popups) is hidden correctly as to not cause confusion with screen readers.
- Used aria-labels to correctly label and identify the navigation elements.
- Set up `<span>`'s within the `<a>` tags that allows the screen reader to recognize that the resumes are PDFs and that they open in new tabs. Then hid the information so that only a user using a screen reader would get it.
- Used a root font size of 100% so that no matter what size the user has their browser set to, it will scale accordingly.
- Used Chrome Dev Tools Lighthouse to audit my site. Originally returned with a 96, I made improvements to bring it to 100.
- Did a full keyboard check to ensure that a user could navigate the site using only a keyboard.
- Used https://webaim.org/resources/contrastchecker/ to make sure that the contrasts of my site met accessibility standards.

### What I learned

Oh, I learned so very much but here's a little snippet:

- How to better make pages accessible, using contrast ratios, semantic HTML, proper aria-labeling, keyboard only testing, and Chrome Lighthouse audits.
- Knew I wanted to go back and improve my code but learned the word **Refactoring**! Excited to go back and improve upon what I've done!
- Learned that when you navigate a user from your website you want to add target="\_blank" and rel="noopener noreferrer" to protect the user (so in other words learned a small amount of cybersecurity, which I am very interested in learning about as well).
- I work best designing from mobile and then going into desktop. My brain seems to work better doing it this way. I have designed the opposite way twice (including this time) and it just doesn't work as well for me.
- Sometimes just removing a word or changing my design slightly can save me literally a couple hours of work. So I learned to check to see if there was a simple answer/fix before digging deep into the complex one.
- Learned that browsers retain and keep information, so that when you hit the back button sometimes you can have unwanted things happen. I learned to reset things via the DOM window to make sure this doesn't happen.
- Local Device Testing. I learned I can connect to my local network and live test devices that I have, this is a huge game changer for me!

### Future Improvements

- Continue improving user interation and accessibility across all pages.
- Refactor my code.
- Adding more JavaScript where it not only makes sense but improves user interaction.
- Continuing to improve on layout and showing off my skills as I learn and grow.
- Updating notes taken because well....I take a lot of notes (and it's fun!).

## Author

- Frontend Mentor - [Challenges](https://www.frontendmentor.io/profile/arielvonlestat)
- LinkedIn - [Joshua Martin](https://www.linkedin.com/in/josh-martin-3b735244a/)
- Contact - [Email](mailto:joshmartin.frontend.dev@gmail.com)

## Changelog

## Version 1.1.0 - 2026-12-08

**Added**

- `<main>` and `<nav>` (using aria-labels) landmarks on every page.
- Created navigation at the bottom of each HTML page to navigate the website and included aria-current so that the user knows which page they are on.
- VoiceOver screen reader would not read PDF resumes (either the real or fun resume). Created both resumes as HTML files so that they could be read.

**Changed**

- Restructured HTML elements on Resumes as it semantically made more sense via changing headings and landmarks.
- Changed skills and resume items to `<ul>` and `<li>` for proper structure.
- Updated quote on About Me page to use `<figure>` and `<figcaption>`.
- Changed decorative images to have an empty alt.
- Updated a descriptive alt for all images on Projects page.
- Used aria-hidden to hide decorative text that could be confusing to user using a screen reader.
- Labeled all links to represent how they behave (opens in new tab, etc) using hidden text.
- Made the original resume PDFs downloadable on HTML pages.

**Fixed**

- Adjusted an issue on Mobile Landscape with text size. Used text-size-adjust to fix it.
- Fixed an issue where VoiceOver spelled "OH HO HO" instead of saying it. Used small-caps to fix it.
