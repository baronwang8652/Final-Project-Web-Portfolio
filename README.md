# Plant Palette

Final Project for **MTM6201 Advanced Web Design with HTML & CSS**

## Live Site

[https://baronwang8652.github.io/Final-Project-Web-Portfolio/](https://baronwang8652.github.io/Final-Project-Web-Portfolio/)

## Figma Design

[https://www.figma.com/design/jmRzfbWDAjY47n12rD11yF/website-mockup?node-id=0-1&t=7P66rH8pN2fztjiK-1](https://www.figma.com/design/jmRzfbWDAjY47n12rD11yF/website-mockup?node-id=0-1&t=7P66rH8pN2fztjiK-1)

## My Process

I started by writing the HTML for the three pages, Home, Menu, and Catering, and then moved on to the CSS. Since there is only one CSS file and the three pages together need a lot of classes, I spent some time working out how to define classes for the layout elements they share.

## Challenges and Solutions

The first difficulty was that I wrote a new class every time I came to a new section. Later on, I realized I was repeating the same layout settings several times. I then reorganized my classes by first deciding which elements could share the same class, so I only had to write those styles once in the CSS.

Another challenge was accessibility, an area I have always had less experience with. Fortunately, there are now many standardized approaches to follow. For this assignment, I referred to Bootstrap's approach and added it to my CSS. I also tried some new ways to improve the user experience, such as making the page scroll more smoothly and changing the cursor to a hand icon when it hovers over clickable elements.

Next was the hamburger menu. Because I didn't write any JavaScript, I looked into how `:target` works in CSS, which let me open the hamburger menu with CSS alone.

As for the breakpoints across the three device sizes, I found an example online that used 1200px as the width between tablet and desktop, so I set my `@media` query to 1199px. This means that once the width reaches 1200px, the page switches to the desktop layout. The switch between mobile and tablet works the same way.

## What I Learned

I really enjoyed this assignment because I got to turn pages I designed myself into a real website that people can browse. After this practice, I think I have a deeper understanding of accessible design, how to define classes, and how to use `@media`.

## Assets and Resources

### Images

- `hero.jpg`: photo by Matheus Bertelli, [Pexels 13871340](https://www.pexels.com/photo/sunlit-hall-with-windows-13871340/)
- `farm-kitchen.jpg`: photo by Alex Urezkov, [Pexels 16251534](https://www.pexels.com/photo/interior-design-of-restaurant-16251534/)
- `event.jpg`: photo by Elina Sazonova, [Pexels 1841584](https://www.pexels.com/photo/kitchen-surrounded-with-green-house-plants-1841584/)
- `room-garden.jpg`: photo by Fatih Erden, [Pexels 10398557](https://www.pexels.com/photo/tables-and-chairs-in-an-empty-restaurant-10398557/)
- `room-pantry.jpg`: photo by Little forest 작은 숲, Pexels [31249672](https://www.pexels.com/photo/modern-sunlit-indoor-dining-area-31249672/)

All photos are free to use under the Pexels License. I cropped them to fit the layout.

### Logo

- `logo.svg`: Plant Palette logo, provided by my instructor in MTM6260 User Experience Foundations

### Icons

- Instagram, Facebook and TikTok icons: Social Media Icons & Logos by Mads Egmose, licensed under CC BY 4.0. I changed the colour for the hover versions.

### Fonts

- DM Sans, from Google Fonts, SIL Open Font License
- Fraunces, from Google Fonts, SIL Open Font License

### Code References

- `.visually-hidden` class: based on Bootstrap

### AI Use

- **Claude Code**: I used it to ask about CSS properties and values, get suggestions on code structure, and review my code.
  - Code written by AI: the Google Fonts import links in the `<head>`.
  - Suggested by AI: `aria-current="page"` for the current nav item, and `scroll-behavior: smooth`.
- **Claude**: helped me check the photo and icon sources, format this README and its asset list, and gave feedback on my reflection. I wrote the reflection text myself.
