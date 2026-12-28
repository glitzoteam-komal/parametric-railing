# Parametric Railing

Two sitting-wave railings along a walkway: curving benches 30.8 m and 39.7 m long, each with a handrail that weaves and rises above the seat on curved uprights.

**[Open the interactive 3D page](https://glitzoteam-komal.github.io/parametric-railing/)**

## What you can do on the page

- Rotate, zoom and pan around the model, or jump to the walk-in view.
- Change the seat height and width, the handrail rise, the largest gap between uprights and the position of the high point. The settings apply to both railings.
- Press **Play wave** to see the shape move, with a slow camera orbit.

## Files

| File | What it is |
|---|---|
| `index.html` | The interactive page. It needs an internet connection to load three.js. |
| `5.gh` | The Grasshopper definition (Rhino 8, millimetres). Both guide curves are stored inside it, so no `.3dm` file is needed. |

## How the shape is made

1. Each guide curve is divided into equal parts.
2. A sine graph sets the seat half-width at each division.
3. A second sine graph moves the handrail back and forth across that width.
4. A bell (Gaussian) graph raises the handrail above the seat.
5. Each upright is a smooth curve through the ground, the seat edge and the handrail.

## Difference between the page and the definition

`5.gh` divides each curve into 200 parts, which leaves some gaps wider than 100 mm. The page instead adds uprights until no clear gap above the seat exceeds the chosen limit (100 mm by default). The flat walkway shown on the page is not part of the definition.

Check local guardrail rules and fabrication drawings before building.
