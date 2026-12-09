# HANDOFF: FitForLife

> HOW TO USE THIS FILE
> 1. Replace every [bracketed text] with your own answer.
> 2. Delete the "Tip" lines when you are done.
> 3. Keep this file inside your project root folder (next to index.html).

---

## 1. Student Information

- **Name:** Diwas, Elvin
- **Course & Section:** [Example: HUMCOM1 - Section A]
- **Root Folder Name:** [Activity Number, Lastname - Folder]
- **Date of Week 1 Check:** [Month Day, Year]
- **No-Switch Policy:** [x] I understand that my theme is LOCKED after the Week 1 check and I cannot change it later.

---

## 2. UX Project Proposal

### 2.1 User Problem
*What real problem will your website help solve? Who has this problem?*

Many people find it hard to start exercising and eating well because fitness information is scattered,
too advanced, or confusing. My website, FitForLife (slogan: "Fitness Made Simple"), helps people become
healthier and more aware of their health by putting simple, reliable fitness information (exercises,
nutrition, a beginner's guide, workout plans, and safety tips) in one place. This supports CLO 3:
identifying a real-world challenge, establishing a website objective, and defining the target audience.

### 2.2 Target Audience
*Describe the people who will use your website.*

- **Age range:** [Example: 15-18 years old]
- **Who they are:** Teenagers, adults, and middle-aged men and women who are beginners at fitness
- **Devices they use:** [Example: Mostly smartphones]
- **Internet access:** [Example: Slow mobile data]
- **Accessibility needs:** [Example: Needs large readable text and strong color contrast]
- **How this affects my design:** Short, simple lessons, a clear 7-link menu, and a "skip to main content" link for easier navigation

### 2.3 Chosen Aesthetic Theme
*How will your website look and feel?*

- **Theme name:** Vintage Burgundy & Cream
- **3 mood words:** motivating, welcoming, simple
- **Why this theme fits my users:** Burgundy represents the strength and determination needed for fitness, while cream and ivory make the site feel welcoming and comfortable for beginners. Together they support the slogan "Fitness Made Simple."


### 2.4 Interface Goals
*What should users be able to do on your website? Make each goal clear and specific.*

1. Users can reach any of the seven pages (Home, Exercises, Nutrition, Beginner's Guide, Workout Plans, Safety, About) from the navigation menu on every page.
2. Users can read the healthy eating basics (balanced meals, protein and carbohydrates, hydration, healthy food choices) on the Nutrition page.
3. Users can find contact details and references through the links in the footer.

---

## 3. Design Tokens Summary
*Copy these from the :root block in css/style.css.*

| Token Name        | Value                          | Where I Use It                                  |
| ----------------- | ------------------------------ | ----------------------------------------------- |
| --burgundy        | rgb(107, 29, 42) / #6b1d2a     | Header, footer, headings, links, table headers  |
| --burgundy-deep   | #4a0f1b                        | Deep burgundy shade (reserved for dark accents) |
| --cream           | #f6efe3                        | Page background                                 |
| --ivory           | #fffbf4                        | Card, table, and note backgrounds               |
| --text            | #2a1418                        | Main text                                       |
| --line            | #e4d6c2                        | Table row borders                               |
| --rose            | #c0394f                        | Glow and keyboard focus outline                 |
| --gold            | #e3b563                        | Small accents (logo ring, button halo)          |
| --glow            | 192, 57, 79                    | Same rose as r, g, b, used for soft glow shadows |
| --radius          | 14px                           | Rounded corners on images, cards, tables        |
| Body font         | "Segoe UI", system-ui, sans-serif | All body text (16px, line height 1.65)       |
| Heading font      | Georgia, "Times New Roman", serif | h1, h2, h3, and the logo text                |

**Note:** My CSS uses its own token names (--burgundy, --cream, and so on) instead of the template's names
(--color-primary, --color-bg, and so on). The mapping is: primary = --burgundy, bg = --cream,
surface = --ivory, text = --text. There is no --space-md token. Spacing is set directly in each rule.

**Contrast check (WCAG AA needs 4.5:1 for normal text):**

| Text color | Background | Ratio | Result |
| ---------- | ---------- | ----- | ------ |
| Text #2a1418 | Cream #f6efe3 | 15.16:1 | Pass (AAA) |
| Text #2a1418 | Ivory #fffbf4 | 16.80:1 | Pass (AAA) |
| Burgundy #6b1d2a (links, headings) | Cream #f6efe3 | 10.02:1 | Pass (AAA) |
| Burgundy #6b1d2a (links, headings) | Ivory #fffbf4 | 11.10:1 | Pass (AAA) |
| White (header, footer, table headers) | Burgundy #6b1d2a | 11.45:1 | Pass (AAA) |
| White | Burgundy deep #4a0f1b | 15.27:1 | Pass (AAA) |
| Rose #c0394f (focus outline) | Cream #f6efe3 | 4.66:1 | Pass (needs 3:1 for non-text) |

*The Project Design Plan listed an earlier palette (#854448, #F2E9D9, #FFF9F0, #493C3D). The built site uses the
darker values above, which give even stronger contrast.*

---

## 4. Folder Structure

```plaintext
[Activity Number, Lastname - Folder]/
├── index.html
├── exercises.html
├── nutrition.html
├── guide.html
├── plans.html
├── safety.html
├── about.html
├── HANDOFF.md
├── README.md
├── LICENSE
├── logo.svg
├── css/
│   └── style.css
└── assets/
    └── images/
```

---

## 5. Progress Log

- [x] **Week 1:** Folder created, :root tokens added, proposal written
- [x] **Week 2:** Semantic HTML, 4-link navigation, form card, centered layout
- [ ] **Week 3:** [To be updated]

---

## 6. Handoff Notes
*Write as if another student must continue your work tomorrow.*

- **What is finished:** Seven linked pages (Home, Exercises, Nutrition, Beginner's Guide, Workout Plans, Safety, About); shared navigation and footer; Nutrition page with four healthy eating tips, two images, and a video link; site published on GitHub Pages
- **What is not finished yet:** [List what is missing, e.g., longer nutrition content, video link label and captions, References section]
- **Accessibility features built in:** skip link, visible keyboard focus outline, alt text on images, responsive layout for small screens, and reduced-motion support.
- **Known problems or bugs:** The video link is labeled with its file name ("nutriton Basics.mp4", which has a typo). Some GitHub checks show a red X on recent commits. [Add any others, or write "None"]
- **Next steps:** Expand the nutrition content with sample meals, add a descriptive label and captions for the video, complete the References section on the About page, and double-check that every image has useful alt text

---

## 7. Sources and Credits

- Centers for Disease Control and Prevention. (2023). [Title of page]. [Link]
- World Health Organization. (2026). [Title: Healthy diet]. [Link]
- World Health Organization. (2020). [Title: Physical activity]. [Link]
- National Health Service. (2026). [Title of page]. [Link]
- Pexels. (2026). *Healthy balanced meal* [Photograph, file: pexels-105648863-10506640.jpg]. https://www.pexels.com/ [Add the photographer's name and the exact photo link]
- Pexels. (2026). *Couple enjoying healthy food together* [Photograph, file: pexels-cup-of-couple-7656760.jpg]. Photographer: Cup of Couple. https://www.pexels.com/
- [Nutrition Basics video ("nutriton Basics.mp4"): add the author or creator, year, and link]
- GitHub. (2026). *GitHub Pages* (used to host the website). https://pages.github.com/
- Diwas, E. (2026). *FitForLife* [Source code repository]. https://github.com/20261949-web/Humcom-Laboratory

