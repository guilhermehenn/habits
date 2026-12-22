# habits

Habit tracker for the browser: register each day and tick the habits you kept. Built in January 2023 during Rocketseat's NLW #11 Setup event.

**[Live demo](https://guilhermehenn.github.io/habits/)**

![habits page with six habits (water, food, running, medicine, reading and study) and five registered days, some of them ticked](assets/screenshot.png)

## What it does

- **Register my day** adds today's date as a new column. Adding the same day twice shows a warning.
- Each habit has one checkbox per day. Ticking a box saves the progress right away.
- The data stays in the browser's `localStorage`, so it is still there after closing the page. Nothing is sent to a server.
- On narrow screens, the layout adapts with a media query.

## Built with

- HTML and CSS
- JavaScript, with the `NLWSetup` helper class from the event, loaded from a CDN
- Google Fonts (Inter and Roboto Mono)

## Run locally

Clone the repository and open `index.html` in your browser. There is nothing to install.

## License

[MIT](LICENSE)
