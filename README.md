# Lakshya Chourasia · Software Engineer

[View the live profile](https://avefoldprofilecard.vercel.app/) · [GitHub profile](https://github.com/lakshya-chourasia) · [Source code](./index.html)

A single-page profile card built for the AveFold software engineering assignment. It highlights my skills in Java, SQL and Python and gives visitors two projects to try.

## Featured projects

| Project | What it does | Source |
| --- | --- | --- |
| [Melophile](https://melophilemusic.vercel.app/) | Stream music in your browser. | [GitHub](https://github.com/lakshya-chourasia/melophile) |
| [CutOut AI](https://cut-out-ai.vercel.app/) | Remove image backgrounds with AI. | [GitHub](https://github.com/lakshya-chourasia/CutOutAi) |

## Run locally

Download `index.html` and open it in a modern browser. The HTML, CSS, JavaScript and SVG artwork are in one file. No installation or build step is required.

## How it works

- The card stacks project links on smaller screens and places them side by side when space allows.
- The theme follows the device preference on first visit. The toggle saves your choice in `localStorage` when available.
- **Email me** opens a dialog with Gmail, the default email app and a copy option. If clipboard access fails, the address is selected for manual copying.

## Browser checks

| Check | Result |
| --- | --- |
| Layout at 320, 390 and 1440 pixels | No horizontal overflow |
| Theme toggle and reload | Dark mode persisted, then switched back to light |
| Contact dialog | Copy confirmation appeared. Close and Escape dismissed the dialog. |
| Project and GitHub links | All three destinations loaded in separate tabs |

The Gmail and default mail links were checked for the correct recipient. No email was sent.
