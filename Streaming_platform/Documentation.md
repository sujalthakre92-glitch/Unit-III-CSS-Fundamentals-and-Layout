# STREAMFLIX – MOVIE AND TV SHOWS WEBSITE

## 1. Introduction

STREAMFLIX is a front-end web development project designed as a movie and TV show streaming platform interface. It is inspired by popular streaming services and provides an attractive layout for displaying featured entertainment content, trending movies, popular movies, TV shows and recommendations.

The website is developed using **HTML5 and CSS3**. HTML is used to create the structure and content of the website, while CSS is used to design its appearance, layout, animations and responsive behaviour.

## 2. Objectives of the Project

- To develop a modern movie streaming platform interface.
- To understand the use of HTML semantic elements and section-based layouts.
- To apply CSS selectors, properties and styling techniques.
- To implement CSS Flexbox and Grid for layout management.
- To create interactive hover effects and smooth navigation.
- To make the website responsive for desktop, tablet and mobile devices.
- To understand the practical application of HTML and CSS in web development.

## 3. Technologies Used

**HTML5**
- Provides the basic structure of the website.
- Creates navigation links, headings, paragraphs, images and content sections.
- Uses semantic elements such as header, nav, main, section and footer.

**CSS3**
- Controls colours, fonts, spacing and backgrounds.
- Implements Flexbox and Grid layouts.
- Adds hover effects, transitions and transformations.
- Provides responsive layouts using media queries.

**External Images**
- Images are loaded from Unsplash through external image URLs.

## 4. Project Structure

The project contains two main files:

- `index.html` – Contains the complete structure and content of the STREAMFLIX website.
- `style.css` – Contains all styling, layout, visual effects and responsive design rules.

Both files should be kept in the same folder.

## 5. Description of Website Sections

### 5.1 Navigation Bar

The navigation bar is placed at the top of the website and contains the STREAMFLIX logo, navigation links, search symbol and profile icon.

It provides links to the Home, Trending, Movies, TV Shows and My List sections. CSS Flexbox is used to align the navigation elements.

### 5.2 Hero Section

The hero section displays the featured title **THE LAST HORIZON**.

It includes:
- Featured content label.
- Movie or show title.
- Match percentage.
- Release year and age rating.
- Season information.
- Short description.
- Play and More Info buttons.

A background image with linear-gradient overlays is used to improve text visibility and create a cinematic appearance.

### 5.3 Trending Now

This section displays five trending entertainment cards:

- Midnight Sky
- Lost World
- The Journey
- Wild Escape
- Dark Mountain

Each card contains an image, title, release year and genre.

### 5.4 Popular Movies

This section displays five movie cards:

- Beyond Reality
- Final Chapter
- Silent Night
- The Unknown
- Adventure Begins

Each movie card contains an image and basic information about the movie.

### 5.5 Popular TV Shows

This section displays five TV show cards:

- Cosmic Stories
- Into The Wild
- Frozen Secrets
- The New Era
- Final Destination

The cards display show images, season information and genres.

### 5.6 Recommended For You

This section contains five recommended entertainment titles:

- Hidden Truth
- Last Mission
- Unknown Planet
- New Beginnings
- Beyond Limits

It provides an additional category of content for the website layout.

### 5.7 About Section

The About section briefly introduces STREAMFLIX as a fictional entertainment platform developed for educational purposes.

### 5.8 Footer

The footer contains:
- Support email address.
- About Us link.
- Home link.
- Movies link.
- TV Shows link.
- Copyright information.

## 6. CSS Concepts Implemented

### 6.1 CSS Reset

The universal selector is used to remove default margin and padding and apply `box-sizing: border-box`.

### 6.2 CSS Variables

CSS variables are declared inside the `:root` selector to maintain consistent colours throughout the website.

Examples:
- `--primary-color`
- `--background-color`
- `--card-color`
- `--text-color`
- `--secondary-text`

### 6.3 Flexbox

Flexbox is used in the navigation bar, hero content information, buttons and footer links to align elements and manage spacing.

### 6.4 CSS Grid

CSS Grid is used to display movie and TV show cards in columns. The number of columns changes according to screen size.

### 6.5 Positioning

The navigation bar uses `position: fixed` to remain at the top while scrolling. The `z-index` property keeps it above other page content.

### 6.6 Hover Effects

The `:hover` pseudo-class changes the appearance of navigation links, buttons, movie cards and footer links when the user moves the pointer over them.

### 6.7 Transitions and Transformations

CSS transitions provide smooth visual changes. The `transform: scale()` property enlarges movie cards when hovered over.

### 6.8 Media Queries

Media queries are used to make the website responsive:

- Desktop: Five movie cards per row.
- Tablet (up to 1024px): Three cards per row.
- Mobile (up to 767px): Two cards per row.
- Small mobile (up to 480px): Smaller text, images and spacing.

## 7. Working of the Project

1. The user opens the `index.html` file in a web browser.
2. The browser reads the HTML structure and loads the linked `style.css` file.
3. CSS styles are applied to the navigation bar, hero section, movie cards and other elements.
4. The user can navigate between sections using the navigation links.
5. Hovering over movie cards and buttons displays visual effects.
6. Media queries automatically adjust the layout according to the screen width.

## 8. Features of the Project

- Modern streaming-platform-inspired design.
- Fixed navigation bar.
- Featured hero banner.
- Trending movie section.
- Popular movies section.
- Popular TV shows section.
- Recommended content section.
- Movie cards with hover animations.
- Smooth scrolling navigation.
- Responsive desktop, tablet and mobile layouts.
- External entertainment-themed images.

## 9. Limitations

- The website is a static front-end design.
- It does not contain a real video streaming system.
- The Play button navigates to the Trending section rather than playing a video.
- The search icon is decorative and does not perform a search.
- The profile icon does not provide user authentication.
- Movie and TV show information is sample content.
- There is no database or backend connection.

## 10. Future Scope

The project can be improved by adding:

- JavaScript-based movie search functionality.
- User registration and login system.
- Real movie information through APIs.
- Video playback functionality.
- User watchlists and favourites.
- Database integration.
- User ratings and reviews.

## 11. Conclusion

The STREAMFLIX project demonstrates the practical implementation of HTML5 and CSS3 concepts in developing a modern entertainment website interface. It covers important web development techniques such as semantic HTML, CSS variables, Flexbox, Grid, positioning, hover effects, transitions, transformations and responsive media queries.

Through this project, the fundamentals of front-end web development and responsive website design are demonstrated in a practical way.
