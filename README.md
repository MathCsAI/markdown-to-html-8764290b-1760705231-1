# Markdown Viewer Application

This is a single-page web application designed to demonstrate the conversion of Markdown content to HTML using `marked.js` and syntax highlighting for code blocks using `highlight.js`. The application is built entirely with vanilla HTML, CSS, and JavaScript, without the need for any build tools or a backend server.

## Features

*   **Markdown to HTML Conversion:** Converts a provided Markdown document (embedded as a data URI) into styled HTML.
*   **Syntax Highlighting:** Automatically applies syntax highlighting to code blocks within the Markdown content using `highlight.js`.
*   **Vanilla Stack:** Uses only HTML, CSS, and JavaScript, with external libraries loaded via CDN.
*   **Responsive Design:** Adapts to different screen sizes for optimal viewing on various devices.
*   **Loading & Error Handling:** Provides visual feedback during content loading and displays error messages if conversion fails.

## Technologies Used

*   **HTML5:** For the page structure.
*   **CSS3:** For styling and responsiveness.
*   **JavaScript (ES6+):** For all client-side logic, including data parsing and DOM manipulation.
*   **[marked.js](https://marked.js.org/):** A Markdown parser and compiler, optimized for speed. Loaded via CDN.
*   **[highlight.js](https://highlightjs.org/):** A syntax highlighter for the web. Loaded via CDN.

## Setup and Usage

This application is a static page and requires no special setup or server to run.

1.  **Save the files:** Save the `index.html`, `README.md`, and `LICENSE` files into a single directory.
2.  **Open `index.html`:** Simply open the `index.html` file in your web browser.

The application will automatically load the embedded Markdown content, convert it to HTML, and display it with syntax highlighting.

## Code Structure

*   `index.html`: Contains the entire application, including HTML structure, embedded CSS for styling, and JavaScript for functionality. It includes `<script>` tags for `marked.js` and `highlight.js` from their respective CDNs.
*   `README.md`: This file, providing documentation for the project.
*   `LICENSE`: The MIT License file.

### Key JavaScript Details

*   **Data URI Parsing:** The `input.md` content is embedded directly in `index.html` as a `data:text/markdown;base64,...` URI. JavaScript decodes this base64 string using `atob()`.
*   **Markdown Parsing:** The `marked.parse()` function is used to convert the decoded Markdown text into HTML.
*   **Syntax Highlighting Integration:** `marked.setOptions()` is used to configure `marked.js` to pass code blocks to `highlight.js` for processing. The `highlight` option within `marked.setOptions` ensures that `highlight.js` is used to highlight code before it's inserted into the DOM.
*   **DOM Manipulation:** The converted HTML is injected into the `<div id="markdown-output">` element.
*   **Event Listener:** The `renderMarkdownFromUri` function is executed once the DOM is fully loaded using `DOMContentLoaded`.

## License

This project is licensed under the MIT License. See the `LICENSE` file for details.