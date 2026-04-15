# Geezer — responsive web design project

A product landing page built in 2018 as part of the freeCodeCamp Responsive Web Design certification. The page is for a fictitious brand called Geezer. This repository is preserved as a record of early front-end work and is not actively maintained.

## Demo

![Animated walkthrough of the Geezer landing page](./src/img/geezer-example.gif)

[View the Geezer demo on GitHub Pages](https://www.karlhorning.dev/fcc-build-a-project-landing-page/)

## Tech stack

- HTML5
- CSS (single stylesheet — fonts, navbar behaviour, section and card layouts, form and footer styles)
- Bootstrap 4 (sticky collapsible navbar, grid, jumbotron, cards, buttons, form controls, responsive embed)
- jQuery 3.3.1 (scroll-triggered navbar style toggle, smooth scrolling)
- Google Fonts (Montserrat, Source Sans Pro)

## freeCodeCamp requirements

The project had to pass 15 user stories defined by freeCodeCamp:

- [x] The page has a `header` element with `id="header"`.
- [x] Inside the header there is an image with `id="header-img"`.
- [x] Inside the header there is a `nav` element with `id="nav-bar"`.
- [x] The nav contains at least three clickable elements, each with class `nav-link`.
- [x] Clicking a `.nav-link` scrolls to the corresponding section.
- [x] An embedded video is present with `id="video"`.
- [x] The page has a `form` element with `id="form"`.
- [x] Inside the form there is an `input` with `id="email"`.
- [x] The email input has placeholder text.
- [x] The email input uses HTML5 validation.
- [x] Inside the form there is a submit input with `id="submit"`.
- [x] Clicking submit sends the email to a mock URL.
- [x] The navbar stays at the top of the viewport.
- [x] The page includes at least one media query.
- [x] The page uses CSS flexbox at least once.

## Installation

1. Clone the repository: `git clone https://github.com/Karl-Horning/fcc-build-a-project-landing-page.git`
2. Navigate to the project directory: `cd fcc-build-a-project-landing-page`
3. Open `index.html` in a web browser.

## Retrospective

Known limitations:

- Images are not optimised.
- No accessibility audit was performed. There are contrast issues between text and background colours.
- On small mobile screens the main heading and CTA button do not scale well, pushing content off the page. This also places a yellow hamburger menu icon against a white background with insufficient contrast.
- jQuery was used for smooth scrolling and navbar behaviour; the course recommended plain CSS and vanilla JS for this project.

### Lighthouse scores

| Category       | Desktop | Mobile |
| -------------- | ------- | ------ |
| Performance    | 94      | 81     |
| Accessibility  | 89      | 89     |
| Best practices | 100     | 100    |
| SEO            | 91      | 91     |

## Acknowledgments

- [Woman lying on bed holding smartphone by Radu Mihai on Unsplash](https://unsplash.com/photos/woman-lying-on-bed-holding-smartphone-VvkSX2NwS4A)
- Earphones photo from Pexels (ID 802958, no longer available)

## License

Released under the [MIT License](./LICENSE) by [Karl Horning](https://github.com/Karl-Horning).
