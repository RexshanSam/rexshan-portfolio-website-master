# 🌐 Immersive 3D Developer Portfolio Platform

A high-performance, interactive 3D personal portfolio application built using WebGL, Three.js, and React. This project replaces the traditional static resume layout with an immersive graphical environment, seamlessly bridging the gap between modern UI engineering and low-level computer graphics to deliver a deeply memorable presentation.

---

## 🛠️ Tech Stack & Core Architecture

* **Framework & Language:** React, TypeScript, Babel
* **Graphics Engine:** WebGL via Three.js (with custom GLSL Shaders)
* **Animation & Motion:** GSAP (GreenSock Animation Platform), Tween.js
* **Asset Optimization:** Webpack configuration (Split `common`, `dev`, `prod` layers)
* **Backend Utilities:** Express (Node.js) server for static production builds

---

## ✨ Key Features

* **Interactive 3D Scene & Environment:** A fully explorable multi-layered virtual room featuring baked models, physical hitboxes, and responsive cursor mechanics.
* **Custom GLSL Shaders:** Hardware-accelerated visual effects, custom mathematical waves, particle fields (such as dynamic coffee steam), and screen static filters.
* **Cinematic Camera Controls:** Mathematically precise camera keyframes and fluid transitions that react dynamically to user navigation and interactions.
* **Stateful Audio System:** An ambient sound manager that dynamically handles layered background soundtracks, interactive keyboard/mouse click effects, and radio sound cues.
* **Responsive React UI Overlay:** A sleek, retro-modern HTML interface shell floating gracefully on top of the WebGL canvas, providing essential accessibility toggles (Mute, FreeCam, Info panels).

---

## 📂 Repository Structure

```text
src/
├── Application/         # Core WebGL lifecycle, renderer, & graphics engine setup
│   ├── Audio/           # Ambient & reactive sound asset management systems
│   ├── Camera/          # Cinematic viewport rigs & keyframe trajectories
│   ├── Shaders/         # Custom GLSL vertex and fragment shader sources
│   ├── UI/              # React components overlay, styling, and UI state triggers
│   ├── Utils/           # Event emitters, dimension trackers, timing engines, and loaders
│   └── World/           # 3D meshes, environment layouts, baking adjustments, and hitboxes
├── server/              # Express backend configured to securely serve production builds
└── bundler/             # Tailored Webpack development and production configuration modules




* **Live Link of Rexshan Inner Portfolio Website:** * (https://rexshan-portfolio-inner-site-master.vercel.app/)
* **Live Link Of Rexshan Portfolio Master Website:** * (https://rexshan-portfolio-website-master.vercel.app/)


# Clone the repository
git clone [https://github.com/RexshanSam/rexshan-portfolio-website-master.git](https://github.com/RexshanSam/rexshan-portfolio-website-master.git)

# Navigate into the project folder
cd rexshan-portfolio-website-master

# Install all project dependencies
npm install

# Start the local development server
npm run dev
