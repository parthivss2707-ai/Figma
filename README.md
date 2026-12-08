# Ex08 Event Registration Web Application
## Date:08/12/2026

## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

### Step 1:
Use frames to represent screens or sections.

### Step 2:
Add column grids for consistent spacing and alignment.

### Step 3:
Insert shapes, text, buttons, and icons.

### Step 4:
Use Auto Layout for flexible, responsive design.

### Step 5:
Define color, text, and effect styles globally for consistency.

### Step 6:
Name layers logically and group related elements.

### Step 6:
Link frames to show navigation or interactions.

### Step 7:
Select the specific frame while generating code using Anima plugin.

## CODE:

page 1
index.html
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="styleguide.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="TV" ><img class="logo" src="img/logo-1.png" />
<div class="rectangle" ></div>
<div class="ADMISSIONS-OPEN" >ADMISSIONS OPEN&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 2026-2027</div>
<div class="div" ></div>
<div class="rectangle-2" ></div>
<p class="text-wrapper" >PG COURSES - MBA /M.E.</p>
<img class="star" src="img/star-1.svg" />
<img class="img" src="img/star-2.svg" />
<p class="p" >UG COURSES - B.E. /B.Tech.</p></div>
</body>
</html>
page 2
global.css
@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-Regular";
  src: local("Inter-Regular");
}
style.css
.TV {
  background-color: var(--color-background-utilities-scrim);
  width: 100%;
  min-width: 1280px;
  min-height: 720px;
  position: relative;
}

.TV .logo {
  position: absolute;
  top: 28px;
  left: 207px;
  width: 845px;
  height: 127px;
  aspect-ratio: 6.65;
  object-fit: cover;
}

.TV .rectangle {
  position: absolute;
  top: 183px;
  left: 17px;
  width: 1242px;
  height: 82px;
  background-color: var(--color-background-warning-default);
}

.TV .ADMISSIONS-OPEN {
  position: absolute;
  top: 200px;
  left: 102px;
  width: 1105px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 40px;
  letter-spacing: 0;
  line-height: normal;
}

.TV .div {
  position: absolute;
  top: 328px;
  left: 91px;
  width: 1137px;
  height: 78px;
  background-color: var(--color-background-danger-secondary-hover);
}

.TV .rectangle-2 {
  position: absolute;
  top: 494px;
  left: 99px;
  width: 1129px;
  height: 83px;
  background-color: var(--color-background-danger-secondary-hover);
}

.TV .text-wrapper {
  position: absolute;
  top: 527px;
  left: 154px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 40px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.TV .star {
  position: absolute;
  top: 337px;
  left: 29px;
  width: 37px;
  height: 42px;
}

.TV .img {
  position: absolute;
  top: 515px;
  left: 35px;
  width: 31px;
  height: 38px;
}

.TV .p {
  position: absolute;
  top: 357px;
  left: 148px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 40px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}
styleguide.css
:root {
  --color-background-utilities-scrim: rgba(255, 255, 255, 0.8);
  --color-background-warning-default: var(--color-primitives-yellow-400);
  --color-background-danger-secondary-hover: var(--color-primitives-red-300);
  --color-primitives-yellow-400: rgba(232, 185, 49, 1);
  --color-primitives-red-300: rgba(252, 179, 173, 1);
  --color-primitives-red-900: rgba(77, 11, 10, 1);
}

/*

To enable a theme in your HTML, simply add one of the following data attributes to an HTML element, like so:

<body data-color-mode="SDS-light">
    <!-- the rest of your content -->
</body>

You can apply the theme on any DOM node, not just the `body`

*/

[data-color-mode="SDS-light"] {
  --color-background-utilities-scrim: rgba(255, 255, 255, 0.8);
  --color-background-danger-secondary-hover: var(--color-primitives-red-300);
}

[data-color-mode="SDS-dark"] {
  --color-background-utilities-scrim: rgba(0, 0, 0, 0.8);
  --color-background-danger-secondary-hover: var(--color-primitives-red-900);
}






## OUTPUT:
<img width="1920" height="1080" alt="Screenshot (56)" src="https://github.com/user-attachments/assets/49934486-f8f0-49f1-b7aa-660a3b144b83" />
<img width="1920" height="1080" alt="Screenshot (55)" src="https://github.com/user-attachments/assets/947ccfb6-a26a-4572-b01c-8c1e519cc4f0" />
<img width="1920" height="1080" alt="Screenshot (57)" src="https://github.com/user-attachments/assets/30ac1dc6-47ac-4501-a861-e0b771224679" />



## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
