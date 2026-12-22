# Numerical Methods Studio — Architecture

## Product design

A bilingual Arabic/English scientific workbench. Arabic uses RTL and English uses LTR; the sidebar language switch persists in local storage. The restrained dark interface uses mint to signal successful convergence, amber for warnings, and violet for the Jacobi method. The equation editor adapts to systems from 2 to 10 unknowns. Core actions include row-rearrangement checks, iteration tables, a convergence plot, saved examples, and CSV export.

## Technical structure

The application is a React, TypeScript, and Vite web project in the Manus Webdev workspace. Numerical routines are isolated in `client/src/lib/numerics.ts`; the interface and bilingual strings are in `client/src/pages/Home.tsx`; styling is in `client/src/index.css`. Saved systems and language preference are stored in browser localStorage. No application backend or database is required. Validation checks finite numeric entries, a usable non-zero diagonal arrangement, and matrix rank/consistency before iteration. Solver outcomes separately report convergence, iteration-limit termination, and numerical divergence.
