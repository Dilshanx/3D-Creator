# 3D Creator

Interactive browser-based 3D studio, model creator, and showroom built with **Next.js 15**, **Three.js**, **React Three Fiber**, and **Tailwind CSS v4**.

**Live Demo:** [3-d-creator.vercel.app](https://3-d-creator.vercel.app)

---

### Highlights
- **Interactive 3D Studio & Showroom:** Dedicated routes for model creation (`app/modelcreator`), inspection (`app/modeldisplay`), and presentation (`app/modelshowroom`).
- **Procedural & Custom 3D Geometry:** Supports enhanced 3D shapes, 3D lettering (`LetterShape`), constructive solid geometry (`three-bvh-csg`), and Spline scene embeds (`@splinetool/react-spline`).
- **Postprocessing & Motion:** Real-time lighting/postprocessing pipeline (`@react-three/postprocessing`) paired with Framer Motion UI transitions and Radix UI / shadcn/ui controls.

### Tech Stack
- **Framework:** Next.js 15, React 19
- **3D & WebGL:** Three.js, React Three Fiber, Drei, Postprocessing, `three-bvh-csg`, Spline
- **UI & Motion:** Tailwind CSS v4, Radix UI, Framer Motion, Sonner, `next-themes`

### Project Structure
```text
├── app/           # Next.js App Router pages (model, modelcreator, modeldisplay, modelshowroom)
├── components/    # 3d-Studio, 3d, Enhanced3DShapes, LetterShape, showcase, layout & UI controls
└── lib/           # Utility helpers
```

### Getting Started
```bash
npm install
npm run dev
```
