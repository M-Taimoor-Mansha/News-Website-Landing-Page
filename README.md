# NEWSTANT. | Corporate News & Intelligence Landing Page

A modern, responsive corporate news and business intelligence landing page built with **HTML5, CSS3, Tailwind CSS, and Vanilla JavaScript**.

NEWSTANT is a front-end news publication concept focused on global business, technology, defence, healthcare, energy, infrastructure, transportation, and corporate strategy. Its editorial layout combines a breaking-news ticker, featured headline, sector navigation, dynamic article feed, strategic M&A tracker, executive updates, and mega-project coverage.

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=flat&logo=tailwind-css&logoColor=white)

---

## Table of Contents

- [Overview](#overview)
- [Project Highlights](#project-highlights)
- [Features](#features)
- [News Categories](#news-categories)
- [Page Sections](#page-sections)
- [Interactive Functionality](#interactive-functionality)
- [Technology Stack](#technology-stack)
- [Project Architecture](#project-architecture)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [How to Use](#how-to-use)
- [Styling and Design System](#styling-and-design-system)
- [Responsive Design](#responsive-design)
- [Images and External Resources](#images-and-external-resources)
- [Customization](#customization)
- [Deployment](#deployment)
- [Current Scope and Limitations](#current-scope-and-limitations)
- [Future Enhancements](#future-enhancements)
- [Troubleshooting](#troubleshooting)
- [License](#license)
- [Author](#author)

---

## Overview

**NEWSTANT** is a corporate news landing page concept for readers interested in global business developments and industry-specific intelligence.

Its editorial structure emphasizes corporate strategy, major investments, mergers and acquisitions, executive appointments, industrial infrastructure, and developments across key business sectors.

The website is a static front-end application. Its article content is stored in a JavaScript data array and rendered dynamically in the browser.

### Project information

| Property | Details |
|---|---|
| Project name | NEWSTANT |
| Repository | [News-Website-Landing-Page](https://github.com/M-Taimoor-Mansha/News-Website-Landing-Page) |
| Website type | Corporate news landing page |
| Architecture | Static front-end |
| Markup | HTML5 |
| Styling | CSS3 and Tailwind CSS |
| Programming language | Vanilla JavaScript (ES6+) |
| Article data | JavaScript array |
| Rendering | Client-side DOM manipulation |
| Backend | Not included |
| Database | Not included |
| Build system | Not required |
| License | MIT |

---

## Project Highlights

- **Corporate editorial identity:** A professional publication layout with a distinctive NEWSTANT brand.
- **Global intelligence ticker:** An animated headline strip for selected business and industry developments.
- **Sector navigation:** Filter the article feed by industry category.
- **Featured editorial story:** A large hero article with an image, category label, headline, and summary.
- **Dynamic article feed:** News cards are generated from structured JavaScript data.
- **Strategic M&A tracker:** A dedicated section for corporate acquisitions and deal information.
- **Boardroom ledger:** Executive appointments and corporate leadership updates.
- **Mega-project watch:** A feature covering major infrastructure projects.
- **Mobile navigation drawer:** A slide-in navigation panel with a background overlay.
- **Responsive layout:** Tailwind CSS utility classes and responsive breakpoints.
- **Lightweight JavaScript:** No JavaScript framework or application runtime is required.

---

## Features

### 1. Global Intelligence Pulse

The page begins with a dark horizontal ticker containing business and industry headlines.

It includes a Global Pulse label, multiple headline items, a continuously animated marquee, and compact high-contrast styling.

The current headlines are hardcoded in the HTML. They are sample editorial content, not a live news feed.

### 2. Corporate Header and Navigation

The main header contains the NEWSTANT brand, desktop navigation links, an Access Terminal button, a search icon button, and a mobile menu trigger.

The header uses sticky positioning, a translucent white background, and backdrop blur.

### 3. Industry Quick-Jump Bar

A horizontally scrollable category bar filters the main article feed.

Available categories:

- All Sectors
- Health
- IT & AI
- Defence
- Transport
- Infrastructure
- Environment
- Energy

Each category button invokes the JavaScript filterCategory() function.

The selected category receives a dark background and white text. Other categories use a light background.

Selecting **All Sectors** restores the complete article feed and displays the featured hero section. Selecting an individual category filters the article feed and hides the hero section.

### 4. Mobile Navigation Drawer

The slide-in mobile navigation drawer includes NEWSTANT branding, regional desk links, boardroom appointments, sector analysis, and a Sign In button.

The drawer is controlled by toggleMobileMenu() in script.js.

Clicking the hamburger button opens or closes the drawer. Clicking the overlay closes it.

### 5. Featured Editorial Story

The hero section highlights a major corporate or global infrastructure story.

It includes a large featured image, category label, prominent headline, supporting summary, dark gradient overlay, and image zoom animation on hover.

On larger screens, the hero uses a two-column layout with the main story occupying approximately two-thirds of the width and secondary headlines occupying the remaining space. On smaller screens, it changes to a single column.

### 6. Secondary Headlines

Three secondary editorial stories appear alongside the featured article:

- TSMC and semiconductor investment.
- Boeing defence and aerospace contracts.
- Novo Nordisk healthcare infrastructure.

Each story includes a category label, headline, and short summary. These are static demonstration headlines in the HTML.

### 7. Strategic M&A Tracker

A dedicated section presents corporate transaction information in individual cards.

Each card contains the acquiring company, target company, transaction value, and deal status.

| Acquirer | Target | Displayed value | Status |
|---|---|---:|---|
| Siemens AG | Altair Engineering | $10.6 Billion | Regulatory clearance |
| BHP Group | Filo Corp | $3.0 Billion | Pending approval |
| Blackstone | AirTrunk Data Centers | $16.1 Billion | Completed |
| Microsoft | G42 AI Lab | $1.5 Billion | Strategic stake |

The cards use different status colors to distinguish transaction stages.

**Important:** These entries are sample content included in the website design. They are not connected to a live M&A database or automatically verified financial information.

### 8. Dynamic Intelligence Feed

The main news feed is rendered dynamically using JavaScript.

The article dataset is defined in script.js as the newsData array.

Each article contains:

| Property | Description |
|---|---|
| category | Industry or sector category |
| title | Article headline |
| summary | Short editorial description |
| meta | Editorial metadata and sample publishing time |
| location | Associated city or location |
| img | Article image URL |

The renderNews() function reads the array and creates article cards inside the news-container element.

Each generated card includes an article image, category, location, headline, summary, editorial metadata, Read Analysis text, decorative arrow, and divider.

Keeping article content in a JavaScript array makes it straightforward to add, remove, or edit stories without manually creating every card in HTML.

### 9. Boardroom Ledger

The Boardroom Ledger presents executive and corporate leadership updates.

It includes executive transition headlines, company and industry labels, a dark branded section header, and individual editorial entries.

The current entries are static HTML content.

### 10. Mega-Project Watch

A sidebar section highlights large infrastructure projects.

Each entry includes a project name, country, displayed project value, and numbered visual indicator.

Current examples include NEOM Oxagon Floating Industrial Port Phase 2 and Western Sydney Airport Terminal Integration.

The section uses a light-blue background and contrasting blue accents.

### 11. Corporate Briefing Newsletter Interface

The footer contains a corporate email input and Join button. It is a visual starting point for a future newsletter subscription feature.

**Current limitation:** The form does not currently validate submissions, save email addresses, or connect to an email marketing service.

### 12. Responsive Footer

The footer includes NEWSTANT branding, a corporate intelligence description, intelligence navigation links, sector navigation links, and the newsletter interface.

Its grid layout adapts to different viewport sizes.

---

## News Categories

The current JavaScript article dataset contains seven sample articles.

| Category | Editorial focus |
|---|---|
| IT | Artificial intelligence, semiconductors, and enterprise technology |
| Defence | Defence contracts, aerospace, and military industry |
| Energy | Renewable energy and energy investments |
| Infrastructure | Large infrastructure and transportation projects |
| Health | Healthcare, pharmaceuticals, and life sciences |
| Transportation | Electric vehicles and automotive industry |
| Environment | Carbon capture and environmental initiatives |

The category filter uses case-insensitive partial matching against each article's category property.

### Adding a category

1. Add a category button in the quick-jump bar in index.html.
2. Set its onclick handler to call filterCategory('CategoryName').
3. Add one or more matching articles to newsData in script.js.

Example category button:

~~~html
<button onclick="filterCategory('Finance')" class="category-btn">
  Finance
</button>
~~~

Example article:

~~~javascript
{
  category: 'Finance',
  title: 'Example Global Financial Markets Headline',
  summary: 'A short description of the financial development.',
  meta: 'MARKETS • 2H AGO',
  location: 'LONDON',
  img: 'https://example.com/article-image.webp',
}
~~~

Replace the example image URL with an image you have permission to use.

---

## Page Sections

| Section | Purpose | Implementation |
|---|---|---|
| Global Pulse | Breaking-news ticker | HTML and CSS animation |
| Main Header | Branding and primary navigation | HTML and Tailwind CSS |
| Quick-Jump Bar | Industry category filtering | HTML and JavaScript |
| Mobile Drawer | Mobile navigation | HTML, CSS, JavaScript |
| Hero Block | Featured editorial story | Static HTML |
| Side Desks | Secondary headlines | Static HTML |
| M&A Tracker | Corporate transaction cards | Static HTML |
| Intelligence Feed | Main article listing | JavaScript-generated HTML |
| Boardroom Ledger | Executive updates | Static HTML |
| Mega-Project Watch | Infrastructure highlights | Static HTML |
| Footer | Corporate information and newsletter UI | HTML and Tailwind CSS |

---

## Interactive Functionality

The project uses a small number of JavaScript functions to power its interactive features.

### renderNews(data)

Responsible for generating article cards.

It finds the news-container element, clears the previous feed, iterates through the supplied article data, generates article card markup, and inserts the cards into the page.

The function accepts an array, allowing the same renderer to display the complete dataset or a filtered selection.

### filterCategory(cat)

Responsible for filtering articles by category.

It updates the active category button styling, checks whether All is selected, filters the newsData array for other categories, renders the resulting articles, hides or restores the hero section, and scrolls the page to the top smoothly.

### toggleMobileMenu()

Controls the mobile navigation drawer.

It retrieves the mobile navigation and overlay elements, checks whether the drawer is hidden, and updates their visibility classes.

### DOM initialization

The application listens for the DOMContentLoaded event. Once the document has loaded, it calls renderNews(newsData) to display the initial article feed.

---

## Technology Stack

| Technology | Usage |
|---|---|
| HTML5 | Semantic structure and page sections |
| CSS3 | Custom styling, animation, hover effects, and responsive behavior |
| Tailwind CSS | Utility-first layout, spacing, typography, colors, and responsive styling |
| Vanilla JavaScript (ES6+) | Article rendering, filtering, mobile navigation, and DOM interaction |
| SVG | Inline interface icons |
| Google Fonts | Inter and Playfair Display |
| Git and GitHub | Version control and source code hosting |

### Tailwind CSS

The project loads Tailwind CSS through its CDN script in index.html:

~~~html
<script src="https://cdn.tailwindcss.com"></script>
~~~

Most layout and component styling uses Tailwind utility classes directly in the HTML.

### Google Fonts

The project imports:

- **Inter:** primary interface and body typography.
- **Playfair Display:** editorial headings and selected brand typography.

These fonts are loaded from Google Fonts.

### JavaScript dependencies

No external JavaScript framework is used. Interactive behavior is implemented with native browser JavaScript.

---

## Project Architecture

The application follows a simple static front-end architecture.

~~~text
User opens the website
         |
         v
     index.html
         |
         +----------------------+
         |                      |
         v                      v
     styles.css             script.js
         |                      |
         v                      v
   Page appearance          newsData array
                                |
                                v
                         renderNews()
                                |
                                v
                         Article cards
                                |
                                v
                       news-container

User selects a category
         |
         v
   filterCategory()
         |
         v
  Filter newsData array
         |
         v
     renderNews()
         |
         v
   Updated article feed

User opens mobile menu
         |
         v
  toggleMobileMenu()
         |
         v
  Drawer and overlay
~~~

There is no server-side rendering, API integration, database, authentication system, or backend service in the current implementation.

---

## Project Structure

~~~text
News-Website-Landing-Page/
│
├── assets/
│   └── favicon.ico
│
├── index.html
├── styles.css
├── script.js
├── LICENSE
└── README.md
~~~

### File descriptions

| File | Responsibility |
|---|---|
| index.html | Main page structure, navigation, ticker, hero story, M&A cards, sidebar sections, footer, and external resource imports |
| styles.css | Custom font styling, background colors, mobile drawer animation, scrollbar behavior, and image hover transitions |
| script.js | Article dataset, dynamic article rendering, category filtering, mobile navigation, and initial page setup |
| assets/favicon.ico | Website favicon |
| LICENSE | MIT License |
| README.md | Project documentation |

**Note:** The stylesheet is named styles.css in the repository. Preserve this exact filename because index.html references it.

---

## Getting Started

### Requirements

- A modern web browser.
- An internet connection for Tailwind CSS CDN, Google Fonts, and externally hosted images.
- Git (optional).
- Visual Studio Code or another code editor (optional).

No Node.js installation, npm packages, build tools, or backend configuration are required for the current project.

### 1. Clone the repository

~~~bash
git clone https://github.com/M-Taimoor-Mansha/News-Website-Landing-Page.git
~~~

### 2. Navigate to the project directory

~~~bash
cd News-Website-Landing-Page
~~~

### 3. Run the project

**Option A: Open directly**

Open index.html in a modern web browser.

**Option B: Visual Studio Code Live Server**

1. Open the project folder in Visual Studio Code.
2. Install the Live Server extension if necessary.
3. Open index.html.
4. Right-click inside the editor.
5. Select **Open with Live Server**.

**Option C: Python local server**

Run:

~~~bash
python -m http.server 5500
~~~

Then visit:

~~~text
http://localhost:5500
~~~

---

## How to Use

### Browse the homepage

Open the website to view the Global Pulse ticker, main navigation, featured story, secondary headlines, M&A tracker, intelligence feed, and sidebar sections.

### Filter articles

1. Find the category bar below the main header.
2. Select a sector such as IT & AI, Defence, Energy, or Health.
3. The main article feed updates to show matching articles.
4. Select All Sectors to restore all available articles.

### Use mobile navigation

1. Open the website on a smaller screen.
2. Select the hamburger menu button.
3. The navigation drawer slides in from the left.
4. Select the overlay to close the drawer.

### Browse the article feed

Scroll down to the Latest Intelligence Feed to browse the sample articles and descriptions.

The current article cards are editorial display components. They do not open separate article pages.

---

## Styling and Design System

The website uses a modern corporate editorial visual language.

### Color palette

| Color | Value | Purpose |
|---|---|---|
| Slate 950 | #020617 | Dark header, ticker, and footer surfaces |
| Slate 900 | #0f172a | Primary dark text and controls |
| Slate 500 | #64748b | Supporting text |
| Slate 100 | #f1f5f9 | Light borders and backgrounds |
| Blue 600 | #2563eb | Primary accent and interactive states |
| White | #ffffff | Main content surfaces |
| Near white | #fdfdfd | Main page background |

### Typography

**Inter** is used for body text, navigation, buttons, labels, article metadata, and supporting descriptions.

**Playfair Display** is used for editorial headlines, the featured story, and selected brand and section headings.

### Layout techniques

The project uses CSS Flexbox, CSS Grid, Tailwind responsive utility classes, sticky positioning, overflow handling, rounded containers, gradient overlays, image transitions, and CSS keyframe animations.

### Image interactions

Article and hero images use the img-transition class. On hover, images scale slightly and their brightness changes, creating a subtle editorial interaction.

---

## Responsive Design

The website uses Tailwind CSS responsive breakpoints to adapt to different screen sizes.

| Screen size | Layout behavior |
|---|---|
| Mobile | Single-column content, mobile navigation drawer, horizontally scrollable categories |
| Medium screens | Two-column article layouts and adaptive content grids |
| Large screens | Full desktop navigation, multi-column hero section, sidebar, and expanded content grids |

Important responsive utilities include md:, lg:, aspect-video, aspect-[16/9], grid-cols-1, md:grid-cols-2, and lg:grid-cols-12.

The main content container has a maximum width of 1600px. The mobile navigation is hidden on large screens, where desktop navigation is displayed instead.

---

## Images and External Resources

The website uses externally hosted article images from the [Project Images Repository](https://github.com/farazc60/Project-Images).

Images are loaded through direct GitHub raw-content URLs. The main hero image and article images are referenced in index.html and script.js.

### External dependencies

| Resource | Purpose |
|---|---|
| Tailwind CSS CDN | Utility CSS framework |
| Google Fonts | Inter and Playfair Display |
| GitHub raw image URLs | Hero and article images |

### Deployment consideration

Because Tailwind CSS, Google Fonts, and article images are loaded externally, an internet connection is required for all resources to display correctly.

For a production publication, consider self-hosting licensed images, optimizing image formats, and configuring a local Tailwind CSS build instead of relying on the CDN.

---

## Customization

### Change the website branding

Open index.html and search for NEWSTANT. Replace the brand text with your preferred publication name. Update occurrences in the header, mobile navigation, and footer.

### Change the breaking-news ticker

Find the Global Intelligence Pulse section in index.html. Edit the headline span elements inside the animated marquee container.

### Change featured headlines

Find the hero-block section in index.html. Update the featured image URL, alternative text, category label, main headline, and article summary. The secondary headlines can be updated in the same section.

### Add or edit news articles

Open script.js and locate newsData.

Add a new article object or edit an existing one:

~~~javascript
{
  category: 'Energy',
  title: 'Your New Article Headline',
  summary: 'Write a concise description of the article.',
  meta: 'ENERGY • 1H AGO',
  location: 'LONDON',
  img: 'https://example.com/your-image.webp',
}
~~~

The article will be included in the rendered feed after the page loads.

### Change the M&A tracker

Find the Strategic M&A Tracker section in index.html. Edit the acquirer, target, transaction value, and status text.

### Change executive and infrastructure updates

The Boardroom Ledger and Mega-Project Watch sections are defined directly in index.html. Edit their headings, descriptions, locations, and values as required.

### Change colors and typography

Most styling is controlled through Tailwind utility classes in index.html. Additional custom styles are located in styles.css.

### Change the mobile drawer

The mobile drawer is controlled by the mobile-nav and mobile-overlay elements in index.html. Its animation and supporting styling are defined in styles.css.

---

## Deployment

NEWSTANT is a static website and can be deployed to any hosting platform that serves HTML, CSS, and JavaScript.

### GitHub Pages

1. Open the repository on GitHub.
2. Navigate to **Settings**.
3. Select **Pages**.
4. Choose the main branch.
5. Select the repository root directory.
6. Save the configuration.
7. Wait for GitHub Pages to publish the website.

### Vercel

1. Sign in to Vercel.
2. Import the GitHub repository.
3. Set the project root directory to the repository root.
4. No build command is required for the current static implementation.
5. Deploy the project.

### Netlify

1. Import the GitHub repository.
2. Set the publish directory to the repository root.
3. Leave the build command empty.
4. Deploy the website.

### Deployment checklist

Before publishing, verify that index.html, styles.css, script.js, and the assets directory are included. Confirm that external image URLs are accessible and that Tailwind CSS and Google Fonts can load. Test the page on desktop and mobile screens.

---

## Current Scope and Limitations

This repository currently provides a static front-end news landing page. It is not a complete news publishing platform or live news aggregation service.

| Feature | Current status |
|---|---|
| Corporate news landing page | Implemented |
| Global Pulse ticker | Static headlines with animation |
| Sticky header | Implemented |
| Desktop navigation | Visual navigation structure |
| Mobile navigation drawer | Implemented |
| Category buttons | Implemented |
| Article category filtering | Implemented |
| Dynamic article rendering | Implemented |
| Featured hero story | Static HTML |
| Secondary headlines | Static HTML |
| Strategic M&A tracker | Static sample content |
| Boardroom Ledger | Static sample content |
| Mega-Project Watch | Static sample content |
| Responsive layouts | Implemented |
| Image hover effects | Implemented |
| Search functionality | Not implemented |
| Live news API integration | Not implemented |
| Individual article pages | Not implemented |
| Article detail navigation | Not implemented |
| Functional M&A database | Not implemented |
| Newsletter submission | Not implemented |
| User authentication | Not implemented |
| Admin dashboard | Not implemented |
| Database or backend | Not included |
| Pagination or archive loading | Not implemented |

### Content and accuracy note

The headlines, transaction values, executive updates, locations, and publishing-time labels in this project are sample website content. They should not be treated as verified current news or financial information.

The ticker is animated, but it does not receive real-time updates. Article metadata is manually supplied in the JavaScript dataset.

### Interface controls that are currently placeholders

Some elements are designed to look interactive but do not yet have complete functionality:

- Access Terminal button.
- Search button.
- Desktop navigation links.
- Several mobile navigation links.
- Read Analysis article actions.
- View All Deals link.
- Load Archive button.
- Newsletter Join button.
- Sign In button.

The category filters and mobile drawer are the primary implemented user interactions.

---

## Future Enhancements

The current project could be expanded into a full corporate news platform.

### News and content management

- Integrate a reliable news API or editorial content backend.
- Build individual article detail pages.
- Add publishing dates and author profiles.
- Implement search by headline and keyword.
- Add pagination or infinite scrolling.
- Add source attribution and article references.
- Support featured and breaking-news management.

### Category and discovery

- Add more industry categories.
- Support multiple category filters.
- Add region-based news browsing.
- Introduce trending stories.
- Add related articles.
- Add advanced search and sorting.

### Corporate intelligence

- Build a searchable M&A database.
- Add transaction timelines.
- Track deal status changes.
- Add company profiles.
- Expand the Boardroom Ledger.
- Add executive profile pages.
- Add project progress tracking.

### User features

- Functional newsletter subscription.
- User registration and authentication.
- Saved articles and reading lists.
- Personalized news preferences.
- Notification preferences.
- User dashboards.

### Technical improvements

- Add a backend and database when dynamic publishing is required.
- Implement secure API integrations.
- Use a production Tailwind CSS build.
- Add image optimization and lazy loading.
- Improve semantic accessibility.
- Add automated tests.
- Add SEO metadata and structured data.
- Implement loading, empty, and error states.
- Avoid inserting untrusted content directly through innerHTML.

These are proposed enhancements, not features included in the current repository.

---

## Troubleshooting

### Website loads without styling

Check that styles.css is located beside index.html and that the stylesheet reference is correct:

~~~html
<link rel="stylesheet" href="styles.css">
~~~

Also check that the Tailwind CSS CDN script can load.

### Article feed is empty

Check that script.js is correctly linked, the newsData array contains valid objects, the news-container element exists in index.html, and the browser console does not show JavaScript errors.

### Category filtering does not work

Check that the category button calls filterCategory() with the expected category name and that article objects use matching category values.

### Mobile navigation does not open

Check that the hamburger button calls toggleMobileMenu(), the mobile-nav and mobile-overlay elements exist, and script.js loads successfully.

### Images are missing

The article images are hosted externally. Check the image URLs and confirm that the external image host is accessible.

### Fonts are not loading

Inter and Playfair Display are loaded through Google Fonts. Check the internet connection or replace the external font imports with locally hosted font files.

### Layout looks different after deployment

Confirm that the Tailwind CSS CDN script is loading and that the deployment includes the correct HTML and CSS files.

---

## License

This project is licensed under the **MIT License**.

Copyright (c) 2026 CodewithTaimoor.

You are free to use, copy, modify, merge, publish, distribute, sublicense, and sell copies of the software, subject to the conditions of the MIT License.

See the [LICENSE](LICENSE) file for the complete license text.

---

## Author

**Muhammad Taimoor Mansha**

- GitHub: [@M-Taimoor-Mansha](https://github.com/M-Taimoor-Mansha)
- LinkedIn: [Muhammad Taimoor Mansha](https://linkedin.com/in/muhammad-taimoor-mansha-a09455228)
- Portfolio: [Personal Portfolio](https://m-taimoor-mansha.github.io/Portfolio/)

---

<p align="center">
  Built with HTML5, CSS3, Tailwind CSS, and Vanilla JavaScript.
  <br><br>
  <strong>NEWSTANT. | Corporate News. Global Intelligence.</strong>
</p>
