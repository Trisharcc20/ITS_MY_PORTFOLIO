# Trisha Chakrabarti — 3D AI/ML Portfolio

A recruiter-facing 3D portfolio customized for **Trisha Chakrabarti**, focused on AI/ML engineering, Python development, data analytics and Generative AI.

The interaction style and component organization are inspired by Akash Malhotra's open-source 3D portfolio template, while the content, visual direction, 3D scene and portfolio identity in this project are customized for Trisha.

## What is already included

- Immersive dark 3D landing experience with a procedural AI core
- Smooth GSAP scroll reveals and parallax motion
- Custom interactive cursor
- Responsive navigation and mobile layout
- AI/ML-focused professional positioning
- About, Expertise, Tech Stack, Journey, Projects, Certifications, Leadership and Contact sections
- Current C-DAC CINE internship information
- Current Recruitment Mantra HR/recruitment experience
- AI/ML, Data, Python, GenAI, AWS, LiDAR and annotation skill positioning
- Downloadable resume
- Project repository links intentionally hidden
- Contact form that opens an email draft without any paid backend

## Main stack

- React + TypeScript
- Vite
- Three.js
- React Three Fiber + Drei
- GSAP
- React Fast Marquee
- React Icons

---

# 1. Run the portfolio on your computer

## Install these free tools first

1. **Node.js** — install the current LTS version.
2. **Git** — install Git for Windows.
3. **VS Code** or **Zed** — either editor works.
4. A **GitHub account** — use `Trisharcc20` for the final repository.

## Open CMD and move to the project folder

Example:

```cmd
cd C:\Users\YourName\Desktop\trisha-3d-portfolio
```

Then install the packages:

```cmd
npm install
```

Start the development server:

```cmd
npm run dev
```

CMD will show a local address similar to:

```text
http://localhost:5173
```

Open it in Chrome or Edge.

## Test the production build before uploading

```cmd
npm run build
npm run preview
```

---

# 2. Where to edit your details later

Almost all portfolio content is kept in one file:

```text
src/data/portfolio.ts
```

Change this file when you need to update:

- phone number
- email
- LinkedIn
- preferred locations
- job titles
- skills
- experience
- projects
- certifications
- achievements

The project GitHub buttons are not included in the visible website now. When your repositories are ready, add a `url` field to each project in `src/data/portfolio.ts`, then add a button in `src/components/Work.tsx`.

To replace the resume, put the new PDF inside `public` and keep this filename:

```text
Trisha_Chakrabarti_Resume.pdf
```

---

# 3. Push it to Trisha's GitHub from a computer that may use another GitHub account

The important point is that **Git commit identity** and **GitHub login identity** are different things.

Use repository-only identity settings so you do not change the other person's global Git configuration.

Open CMD inside the portfolio folder and run:

```cmd
git init
git config user.name "Trisha Chakrabarti"
git config user.email "trishachakrabarti7@gmail.com"
```

Check that the settings apply only to this project:

```cmd
git config user.name
git config user.email
```

Now add and commit the files:

```cmd
git add .
git commit -m "Build Trisha AI ML 3D portfolio"
git branch -M main
```

## Create the empty repository on GitHub

Sign in to:

```text
https://github.com/Trisharcc20
```

Create a new empty repository named:

```text
trisha-3d-portfolio
```

Do not initialize it with a README because this project already has one.

Then return to CMD:

```cmd
git remote add origin https://github.com/Trisharcc20/trisha-3d-portfolio.git
git push -u origin main
```

During the first push, Git may open a browser sign-in window. Sign in with **Trisha's GitHub account**.

If the computer automatically uses another GitHub account, remove the saved GitHub credential from **Windows Credential Manager**, then run the push command again and sign in as Trisha. This changes the authentication used for the push; the local `git config` commands above do not change the other person's global Git identity.

If you already added the wrong remote, fix it with:

```cmd
git remote set-url origin https://github.com/Trisharcc20/trisha-3d-portfolio.git
```

Check it with:

```cmd
git remote -v
```

---

# 4. Host it for free on Vercel

1. Go to Vercel and sign in with Trisha's GitHub account.
2. Choose **Add New Project**.
3. Import `trisha-3d-portfolio`.
4. Vercel should detect Vite automatically.
5. Keep the default build command:

```text
npm run build
```

6. Keep the output directory:

```text
dist
```

7. Click **Deploy**.

After deployment you will receive a public portfolio URL. Every future Git push to the connected branch can trigger a new deployment.

---

# 5. Future upgrade plan

When the project repositories are ready:

- add GitHub links to the project cards
- add live demo links
- add screenshots or short project videos
- connect a real contact form service if required
- add an optional "Ask Trisha AI" portfolio assistant
- replace the procedural 3D AI core with a custom Blender/GLB model if you want an even more character-driven experience
- add verified credential links when available

---

## Portfolio positioning used in this version

**Trisha Chakrabarti**  
AI/ML Engineer · Python Developer · Data Analytics · Generative AI

Based in Kolkata, India. Open to relevant opportunities in Kolkata, Bengaluru, Gurugram, Noida and remote environments.

## License and attribution

This customized project is provided under the MIT License. The design direction is inspired by the MIT-licensed open-source 3D portfolio project by Akash Malhotra. See `LICENSE` for details.
