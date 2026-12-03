# Noman Khan — Personal Portfolio

A single-page portfolio site for an AI/ML engineer, built with plain HTML, CSS, and JavaScript. No build step, no framework, no dependencies to install. Open `index.html` and it runs.

## Live Site

Deployed with GitHub Pages:

https://nomankhan0347893-web.github.io/vcard-personal-portfolio/

## What This Site Contains

The site is organized into five sections, reachable from the navigation bar.

About describes the work and the services offered. Resume lists education, experience, and technical skills. Portfolio is the main section and holds the project grid described below. Blog is a placeholder section with sample entries. Contact provides a form and a map.

The portfolio section is the part that matters. Every project card carries a thumbnail, a title, a category, and a link to its source repository. Projects are filterable by category: Data Analytics, Machine Learning, Computer Vision, Generative AI, AI Agents, and AI Automation.

## Project Cards

Each card links to one of two places, depending on what the project is.

Notebook-based projects link to the notebook or report file inside the `mentorship-program-devsil` repository.

Application projects link to their own repository and, where the app is deployed, to a live Streamlit demo. A deployed application is the stronger signal to a reviewer, so those cards show both a Repository link and a Live Demo link.

The full list of projects shown, and where each one links:

| Project | Category | Links to |
|---|---|---|
| Pakistan Population Data Analysis | Data Analytics | Notebook in mentorship repo |
| Google Play Store Data Analysis | Data Analytics | Notebook in mentorship repo |
| Apple App Store Data Analysis | Data Analytics | Notebook in mentorship repo |
| Customer Support Ticket Resolution Analysis | Data Analytics | Notebook in mentorship repo |
| TempPredict: Weather Trend Forecasting | Machine Learning | Notebook in mentorship repo |
| TBM Penetration Rate Prediction | Machine Learning | Notebook in mentorship repo |
| HR Analytics: Employee Attrition Prediction | Machine Learning | Notebook in mentorship repo |
| Machine Learning Portfolio Dashboard | Machine Learning | Streamlit app repository and demo |
| Parking Space Detection | Computer Vision | Repository and live demo |
| Vehicle Number Plate Detection | Computer Vision | Repository and demo |
| Currency Note Recognition | Computer Vision | Repository and demo |
| Document Scanner | Computer Vision | Repository and demo |
| Road Pothole Detection | Computer Vision | Repository and demo |

## Running Locally

No installation is required. Clone the repository and open the entry file in a browser.

```bash
git clone https://github.com/nomankhan0347893-web/vcard-personal-portfolio.git
cd vcard-personal-portfolio
```

Then open `index.html` in a browser, or serve the folder locally if you prefer:

```bash
python -m http.server 8000
```

and visit `http://localhost:8000`.

## Project Structure

```
vcard-personal-portfolio/
├── index.html                 Main page: markup for all five sections
├── privacy.html               Privacy page
├── assets/
│   ├── css/
│   │   └── style.css          All styling, including the project card grid
│   ├── js/
│   │   └── script.js          Navigation, filtering, and the contact form
│   └── images/                Project thumbnails, icons, and profile photo
├── website-demo-image/        Desktop and mobile screenshots
├── LICENSE
└── README.md
```

## Editing a Project Card

Project cards live inside the `<ul class="project-list">` block in `index.html`. Each card follows this shape:

```html
<li class="project-item active" data-filter-item data-category="computer vision">
  <figure class="project-img">
    <a href="LIVE_DEMO_URL" target="_blank" rel="noopener">
      <div class="project-item-icon-box">
        <ion-icon name="eye-outline"></ion-icon>
      </div>
      <img src="./assets/images/thumbnail.png" alt="Description" loading="lazy">
    </a>
  </figure>

  <h3 class="project-title">Project Name</h3>
  <p class="project-category">Computer Vision</p>

  <div class="project-links">
    <a href="REPOSITORY_URL" target="_blank" rel="noopener" class="project-link">
      <ion-icon name="logo-github"></ion-icon>
      <span>Repository</span>
    </a>
    <a href="LIVE_DEMO_URL" target="_blank" rel="noopener" class="project-link project-link--demo">
      <ion-icon name="open-outline"></ion-icon>
      <span>Live Demo</span>
    </a>
  </div>
</li>
```

To add a project, copy one card, change the `data-category`, the image path, the title, and both URLs. The `data-category` value must match one of the filter buttons, in lowercase, for the card to appear under that filter.

To add a new category, add a matching button to both the `.filter-list` block and the mobile `.select-list` block near the top of the portfolio section, then use the same lowercase value on the cards.

## Design Notes

The layout is responsive across mobile, tablet, and desktop. The dark theme and accent color are defined as CSS custom properties at the top of `style.css`, so changing the palette takes one edit rather than many.

## Contact

- GitHub: https://github.com/nomankhan0347893-web
- LinkedIn: https://www.linkedin.com/in/noman-khan-95787139b/
- Kaggle: https://www.kaggle.com/nomankhan113
- Email: nomankhan0347893@gmail.com

## License

MIT. See [LICENSE](LICENSE).
