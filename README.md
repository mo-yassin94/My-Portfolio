[README_1.md](https://github.com/user-attachments/files/36294337/README_1.md)
# Mostafa Yassin — Portfolio

Personal portfolio of **Mostafa Yassin**, a data analyst and front-end developer based in Cairo, Egypt.

**Live site:** [mostafa-yassin94.vercel.app](https://mostafa-yassin94.vercel.app/)

![Portfolio preview](docs/preview.jpg)

## About

I turn raw data into clear reports and dashboards using Excel, Power BI, Python and SQL. I also build fast, responsive websites with WordPress and modern front-end tools.

## What's on the site

| Section | Content |
| --- | --- |
| Hero | Introduction, contact links and a portrait framed like a spreadsheet cell |
| Skills | Grouped into three tracks: data analysis, web development, and cloud, AI and workflow |
| Experience | Work history as a timeline, most recent first |
| Projects | Live websites and internal tools, with what I did, the stack and a link to each |
| Certifications | IBM, AWS and Udacity certificates, each with a verification link |
| Education & languages | Degree and language levels on the CEFR scale |
| Contact | Email, phone, LinkedIn and GitHub |

## Skills

**Data analysis**
- **Excel:** pivot tables, Power Query, XLOOKUP, INDEX/MATCH, conditional formatting, dashboards
- **Power BI:** data modelling, DAX, Power Query (M), KPI dashboards, report design
- **Python:** Pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook
- **SQL:** MySQL, SQL Server
- Data cleaning, exploratory analysis (EDA), data visualisation, KPI reporting

**Web development**
- HTML5, CSS3, JavaScript, React.js, Bootstrap, Tailwind CSS
- PHP, Node.js, MySQL
- WordPress, Elementor, WooCommerce, SEO
- C# / .NET, SQL Server, Crystal Reports

**Cloud, AI and workflow**
- AWS, AI fundamentals, Vercel
- Git, GitHub, Vite

## Certifications

| Certificate | Issuer | Verify |
| --- | --- | --- |
| Artificial Intelligence Fundamentals with Capstone Project | IBM SkillsBuild, Jan 2026 | [Credly](https://www.credly.com/badges/80c6b1cf-aafb-4047-b8a6-08a2eac226d1) |
| Artificial Intelligence Fundamentals | IBM SkillsBuild, Jan 2026 | [Credly](https://www.credly.com/badges/dbde8a0e-dc11-4f2c-8453-e5a5160af13b) |
| AWS Certified Cloud Practitioner | Amazon Web Services | [Credly](https://www.credly.com/badges/eebc25e1-cf91-4509-9d01-3ceb9f6a6402/linked_in_profile) |
| Professional Front-End Developer | Udacity | [Udacity](https://www.udacity.com/certificate/e/62d7c02a-8445-11ec-b6ac-3705c6eccc52) |

## Built with

- HTML, CSS and vanilla JavaScript, with no UI framework
- [Vite](https://vitejs.dev/) for the dev server and production build
- Google Fonts: Bricolage Grotesque and IBM Plex Sans
- Hosted on [Vercel](https://vercel.com/)

The site is responsive down to small phones, supports keyboard navigation with visible focus, and respects the reduced-motion setting.

## Project structure

```
.
├── index.html        # All page content and sections
├── style.css         # Design tokens, layout and responsive styles
├── main.js           # Mobile menu, active nav link, footer year
├── public/           # Images served as-is (portrait, certificate badges)
├── docs/             # README preview image
├── package.json      # Scripts and dependencies
└── postcss.config.js, tailwind.config.js
```

## Run locally

You need [Node.js](https://nodejs.org/) 22 or later.

```bash
git clone https://github.com/mo-yassin94/My-Portfolio.git
cd My-Portfolio
npm install
npm run dev
```

Then open the local address Vite prints, usually `http://localhost:5173`.

To make and check a production build:

```bash
npm run build     # outputs to dist/
npm run preview   # serves dist/ locally
```

## Deployment

Every push to `main` deploys automatically to Vercel. Vercel runs `npm run build` and serves the `dist/` folder.

## Updating content

- **Text, skills, projects and experience:** edit `index.html`. Each section is marked with a comment, such as `<!-- PROJECTS -->`.
- **Portrait:** replace `public/mostafa.jpg` and keep the same file name.
- **New certificate:** add the badge image to `public/`, then copy one `<li class="cert">` block in `index.html` and change its text and links.
- **Colours and fonts:** change the variables at the top of `style.css`.

## Contact

- **Email:** [mostafa.yassin94@outlook.com](mailto:mostafa.yassin94@outlook.com)
- **LinkedIn:** [mostafa-ahmed](https://www.linkedin.com/in/mostafa-ahmed-5018b421a/)
- **GitHub:** [mo-yassin94](https://github.com/mo-yassin94)

---

© Mostafa Yassin
