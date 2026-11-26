# YATRA NOVA – UI Replica

A responsive React/Vite recreation based on the screenshots supplied in the conversation. It includes a schematic rail topology, selectable what-if scenarios, custom controls, conflict alerts, an explainable recommendation panel and before/after metrics.

## Run locally

1. Install Node.js (18+ recommended).
2. Open this folder in VS Code.
3. In the terminal run:

```bash
npm install
npm run dev
```

4. Open the local URL printed by Vite (usually http://localhost:5173).

## Build for deployment

```bash
npm run build
```

Deploy the generated `dist` folder to Vercel, or import the project repository into Vercel. Vercel will detect Vite automatically.

## Notes

- This is a frontend simulation prototype; it is not connected to Indian Railways, live train feeds, or signalling equipment.
- Scenario outcomes and operational metrics are illustrative demo values, not real operational predictions.
- The screenshots supplied show a mobile view of selected dashboard sections. Other unseen portions of the original website cannot be guaranteed pixel-identical.
