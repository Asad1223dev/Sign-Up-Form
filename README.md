# Sign-Up Form

A split-screen user registration interface built with semantic HTML5 and CSS3. Designed with a dark slate aesthetic (`#16202A`) and emerald accents (`#10B981`), the project focuses on clean form layout, native browser validation, and interactive state styling.

## Overview

This project implements a two-column sign-up experience pairing a visual illustration panel (`Form.jpeg`) with a structured registration form. It relies purely on HTML5 constraint attributes and CSS pseudo-classes to provide visual feedback without external libraries or JavaScript.

## Key Features

- **Split-Screen Architecture:** Flexbox-based two-column layout combining an illustration panel with the form container.
- **Form Controls:** Includes inputs for First Name, Last Name, E-mail, Phone Number, Password, Confirm Password, and a Terms & Conditions agreement wrapped in a semantic `<fieldset>`.
- **HTML5 Native Validation:** Enforces input rules using standard attributes (`required`, `type="email"`, `minlength`, `maxlength`, `min`, `max`).
- **Interactive Input States:**
  - **Focus (`:focus`):** Highlights the active field with a light grey border (`#d3d3d3`) and subtle box-shadow.
  - **Valid (`:user-valid`):** Applies a green border when entered data meets field constraints.
  - **Invalid (`:user-invalid`):** Applies a red border when field requirements are not met.
- **Button Micro-Interactions:** `Submit` and `Reset Form` buttons elevate by `-3px` (`translateY(-3px)`) on hover with a bright green border transition.

## Built With

- **HTML5** — Semantic markup and native form validation
- **CSS3** — Flexbox layout, custom state styling, and hover transitions

## Project Structure

Sign-Up-Form/
├── index.html      # Main HTML document and form markup
├── style.css       # Stylesheet for layout, palette, and interactive states
├── Form.jpeg       # Left-panel illustration asset
└── README.md       # Project documentation

## Getting Started

1. Clone the repository: `git clone https://github.com/Asad1223dev/Sign-Up-Form.git`
2. Navigate to the project directory: `cd Sign-Up-Form`
3. Open `index.html` directly in your browser, or launch it using a local development server (such as VS Code Live Server).

## Scope & Limitations

- **Client-Side Only:** Form submission targets a placeholder endpoint (`action="#"`) with no backend processing.
- **No JavaScript Logic:** Live password-matching between the `Password` and `Confirm Password` fields is not implemented in this version.

## Author

- **Asad Ali** — [@Asad1223dev](https://github.com/Asad1223dev)
