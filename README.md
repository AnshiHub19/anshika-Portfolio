# Anshika Aggarwal — Portfolio

A responsive, static personal portfolio built with React, TypeScript, Vite and Framer Motion. The site uses the supplied portrait and current resume, and is configured for Netlify deployment.

## Run locally

1. Install Node.js 18.18+ (or a current LTS release).
2. Open this folder in Cursor or a terminal.
3. Install dependencies:

   ```bash
   npm install
   ```

4. Start the development server:

   ```bash
   npm run dev
   ```

5. Open the local URL printed by Vite (usually http://localhost:5173).

## Production build

```bash
npm run build
npm run preview
```

The production site is generated in `dist/`.

## Deploy to Netlify

### Option A — Git-based deployment

1. Push this project folder to a GitHub repository.
2. In Netlify, choose **Add new site → Import an existing project**.
3. Select the repository.
4. Use the settings below (also defined in `netlify.toml`):
   - Build command: `npm run build`
   - Publish directory: `dist`
5. Deploy. No environment variables or paid APIs are required.

### Option B — Manual deploy

1. Run `npm install` and `npm run build` locally.
2. Drag the generated `dist` folder into Netlify's manual deploy area.

## Personalize later

- Replace `public/images/anshika-profile.webp` to change the portrait. Keep the same filename or update the image path in `src/App.tsx`.
- Replace `public/resume/anshika-aggarwal-resume.pdf` to update the downloadable resume. Keep the same filename or update the `resume` constant in `src/App.tsx`.
- Edit project details, skills, links and timeline content in `src/App.tsx`.
- Edit visual styling in `src/styles.css`.

## Project notes

- ParkXcel and SurfaceGuard AI descriptions are based on the supplied resume and project brief.
- Heavy Equipment Selling Price Prediction is included based on the supplied resume.
- The supplied brief mentioned an AI Career Assistant but did not provide an implementation or supporting repository details, so it is intentionally not presented as a completed project.
- Project dashboard and model visuals are original illustrative UI concepts, not screenshots or claims of measured results.
- Contact uses a direct `mailto:` link; no fake message form is included.
- The site respects `prefers-reduced-motion` and uses semantic links, buttons and section landmarks.
