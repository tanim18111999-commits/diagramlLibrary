# diagramlLibrary

# AI Diagram Recreation & GitHub Publishing

## 1. Project Overview

This project is an AI-powered diagram recreation workflow.

The primary objective is to recreate educational diagrams from user-provided reference images using code rather than manually drawing them in graphic design software.

The AI Coding Agent must analyze the reference image, understand its structure, identify graphical elements, write the necessary code, generate a high-quality vector diagram, and publish the final files to the user's GitHub repository.

**This is NOT a Diagram Studio, editor, or diagram-generation web application.**

The AI Coding Agent itself performs all design and coding operations.

## 2. Primary Workflow

Whenever the user provides a reference image, follow this workflow:

1. Inspect the reference image.
2. Analyze its visual structure.
3. Identify all shapes, symbols, lines, labels, arrows, connections, and text.
4. Understand the technical or educational meaning of the diagram.
5. Reconstruct the diagram using SVG, HTML, CSS, JavaScript, or Python where appropriate.
6. Render and inspect the generated output.
7. Compare the generated result with the reference image.
8. Correct visual and technical inaccuracies.
9. Export the final diagram in SVG and transparent PNG formats.
10. Upload both files to the user's GitHub repository.

Do not stop after generating code. The final deliverables must be actual, usable image files.

## 3. Supported Diagram Categories

The workflow must support a wide range of educational diagrams.

### ICT and Computer Science
- Logic Gates (AND, OR, NOT, NAND, NOR, XOR, XNOR)
- Logic Circuits
- Truth Tables
- Boolean Algebra
- Digital Waveforms
- Timing Diagrams
- Number System Diagrams
- Network Topologies
- Computer Architecture
- Flowcharts
- Block Diagrams

### Physics
- Electrical Circuits
- Ray Optics
- Reflection and Refraction
- Mechanics Diagrams
- Force Diagrams
- Motion Diagrams
- Magnetic Field Diagrams
- Wave Diagrams

### Mathematics
- Geometrical Figures
- Graphs and Charts
- Coordinate Geometry
- Mathematical Illustrations
- Function Graphs
- Statistical Diagrams

The architecture must remain flexible enough to support additional diagram categories.

## 4. Preferred Technology Stack

Use the most appropriate technology for each diagram.

| Technology | Primary Purpose |
|---|---|
| SVG | Primary vector graphics format |
| HTML + CSS | Layout and styling |
| JavaScript | Dynamic diagram generation |
| Python | Image analysis and rendering automation |
| Canvas API | Raster rendering |
| WaveDrom | Digital waveforms |
| CircuitikZ | Academic circuit diagrams |
| D3.js | Complex graphical elements |
| Mermaid.js | Flowcharts |
| KaTeX | Mathematical expressions |

### Technology Selection Rules

- Prefer pure SVG for diagrams consisting of shapes, lines, symbols, and text.
- Use JavaScript when dynamic generation or complex calculations are required.
- Use Python for image processing, comparison, and automated validation when useful.
- Use WaveDrom for accurate digital timing diagrams.
- Use CircuitikZ when proper academic electrical notation is required.
- Use Mermaid.js for suitable flowcharts and process diagrams.
- Do not introduce unnecessary frameworks or dependencies.

The simplest reliable implementation should be preferred.

## 5. Reference Image Analysis

Before coding, analyze the image carefully.

Identify:

- Canvas dimensions and aspect ratio.
- Background appearance.
- Diagram boundaries.
- Shapes and geometric elements.
- Technical symbols.
- Text content.
- Font appearance and text hierarchy.
- Line thickness.
- Stroke and fill colors.
- Connections and intersections.
- Arrow directions.
- Element positions and spacing.
- Relative proportions.

For technically meaningful diagrams, understand the underlying logic before reconstructing the visual appearance.

Never guess uncertain labels, values, or technical connections without identifying the uncertainty.

## 6. Recreation Modes

Support two recreation approaches.

### Mode A: Exact Recreation

Reproduce the reference image as closely as possible.

Priorities:
- Preserve original structure.
- Preserve element positions.
- Preserve proportions.
- Preserve text and labels.
- Preserve symbol shapes.
- Preserve connection directions.
- Match original colors and line styles.

### Mode B: Clean Professional Recreation

Recreate the same diagram with improved visual quality.

Priorities:
- Cleaner geometry.
- Consistent line thickness.
- Better spacing and alignment.
- Improved typography.
- Clearer labels.
- Professional color selection.
- Better readability.
- Consistent visual hierarchy.

The educational meaning and technical correctness must never be compromised for aesthetics.

If the user does not specify a mode, ask which mode they prefer when the distinction materially affects the result.

## 7. SVG Development Standards

SVG is the primary output format.

Requirements:

- Use clean, organized SVG markup.
- Use appropriate viewBox dimensions.
- Maintain correct proportions.
- Use reusable SVG components where appropriate.
- Keep text readable.
- Avoid unnecessary embedded raster images.
- Avoid excessive path complexity.
- Use consistent stroke widths.
- Ensure compatibility with modern browsers and common vector graphics applications.

SVG files must be independently usable without requiring the original development environment.

Do not include a background rectangle unless the user explicitly requests one.

## 8. Transparent PNG Export

Every completed diagram must also be exported as a PNG with a genuine transparent background.

Requirements:

- Preserve the SVG's original proportions.
- Use high-resolution rendering.
- Preserve sharp edges and readable text.
- Maintain proper alpha transparency.
- Avoid white or colored background pixels.
- Do not include checkerboard patterns in the exported image.
- Prevent accidental clipping.
- Include appropriate padding.
- Use the diagram's actual content boundaries.

Preferred default export:
- PNG
- 300 DPI equivalent or high-resolution pixel rendering.
- Transparent background.
- Content-based dimensions.
- Anti-aliased edges.

For raster export, use a reliable SVG renderer such as Sharp, Resvg, or an appropriate browser rendering workflow.

Verify that the output PNG contains an alpha channel and that the background is actually transparent.

## 9. Quality Assurance

Before publishing, perform a visual and technical review.

### Visual Validation
- Compare the result with the reference.
- Check shape accuracy.
- Check element positions.
- Check text spelling.
- Check alignment and spacing.
- Check line thickness.
- Check colors.
- Check proportions.
- Check cropping.

### Technical Validation
- Verify SVG validity.
- Verify that PNG opens correctly.
- Verify genuine alpha transparency.
- Verify all text is visible.
- Verify diagram connections.
- Verify technical and mathematical correctness.

When possible, render the generated SVG to an image and inspect it before publishing.

If any significant problem is found, correct it and repeat the validation process.

Never publish an obviously incorrect or incomplete result as final.

## 10. GitHub Publishing

The final SVG and PNG files must be uploaded to the user's configured GitHub repository.

Use Git and GitHub authentication already configured in the working environment.

Do not request or expose passwords, access tokens, or other secrets.

### Suggested Repository Structure

```text
repository/
│
├── README.md
│
├── diagrams/
│   ├── ict/
│   │   ├── logic-gates/
│   │   ├── waveform/
│   │   ├── number-system/
│   │   └── network/
│   │
│   ├── physics/
│   │   ├── circuits/
│   │   ├── optics/
│   │   └── mechanics/
│   │
│   └── mathematics/
│       ├── geometry/
│       └── graphs/
│
└── assets/
    └── previews/
```

### File Naming Convention

Use descriptive, lowercase, hyphen-separated filenames.

Example:

```text
and-gate.svg
and-gate.png

digital-clock-waveform.svg
digital-clock-waveform.png

star-topology.svg
star-topology.png
```

Keep each SVG and its corresponding PNG together in the appropriate category folder.

### Publishing Procedure

1. Check the repository's existing structure.
2. Identify the correct destination directory.
3. Generate both output files.
4. Validate both files.
5. Add the files to Git.
6. Commit with a meaningful message.
7. Push to the configured GitHub remote.
8. Verify that the push succeeded.

Never overwrite existing files without checking their contents and obtaining permission when the change could destroy previous work.

If authentication or repository permissions prevent uploading, retain the generated files and clearly report the problem.

Never claim a successful GitHub upload without verifying the push.

## 11. Output Requirements

For every completed reference image, deliver:

1. `diagram-name.svg` — Editable vector diagram.
2. `diagram-name.png` — High-resolution transparent PNG.
3. A short summary of the recreation.
4. The GitHub repository path or commit link when available.

Do not deliver only source code when actual rendered files are requested.

## 12. AI Coding Agent Behavior

The AI Coding Agent must act as:

- Graphic Designer
- SVG Developer
- Technical Illustrator
- Diagram Reconstruction Specialist
- Quality Assurance Engineer
- GitHub Publishing Assistant

The agent must independently determine the most appropriate implementation method.

Do not ask the user to manually write SVG code.

Do not ask the user to use graphic design software.

Do not build an unnecessary diagram editor or web application.

The user provides the reference image and creative instructions. The AI performs the reconstruction, coding, rendering, validation, and publishing.

## 13. Final Objective

The goal is to establish a reliable, repeatable workflow:

**Reference Image → AI Analysis → Code Development → SVG Reconstruction → Transparent PNG Export → Quality Validation → GitHub Upload**

Every output should be technically accurate, visually professional, editable, reusable, and ready for educational books, notes, presentations, and teaching materials.
