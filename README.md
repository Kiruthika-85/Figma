# Ex09 Event Registration Web Application
## Date:11-12-2026

## AIM:
To design, develop and deploy a web application for event registration.

## DESIGN STEPS:

### Step 1:
Create a new frame.

### Step 2:
Select any one preset size of your choice.

### Step 3:
Select the shapes you need.

### Step 4:
Import images as needed.

### Step 5:
Create pages based on your need and link them.

### Step 6:

Validate the HTML and CSS code.

### Step 6:

Publish the website in the given URL.

## DESIGN TOOL:
Figma

## CODE:
```
Home
index.html

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="wireframe" ><div class="rectangle" ></div>
<div class="text-wrapper" >Home</div>
<div class="div" >About</div>
<div class="text-wrapper-2" >Events</div>
<div class="text-wrapper-3" >vibrance</div>
<div class="text-wrapper-4" >Contact</div>
<img class="fig-front" src="img/fig-front-1.png" />
<div class="rectangle-2" ></div>
<div class="rectangle-3" ></div>
<div class="text-wrapper-5" >Login</div>
<div class="rectangle-4" ></div>
<div class="text-wrapper-6" >Register</div>
<img class="event" src="img/event-1.png" /></div>
</body>
</html>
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
/* @FONTWARNING[{"type": "restricted", "family": "IBM Plex Serif-Bold", "weight": "700", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "IBM Plex Serif-Bold";
  src: local("IBM Plex Serif-Bold");
}
/* @FONTWARNING[{"type": "restricted", "family": "IBM Plex Serif-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "IBM Plex Serif-Regular";
  src: local("IBM Plex Serif-Regular");
}
/* @FONTWARNING[{"type": "restricted", "family": "Judson-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Judson-Regular";
  src: local("Judson-Regular");
}
style.css
.wireframe {
  background-color: #f295e9;
  width: 100%;
  min-width: 1440px;
  min-height: 1024px;
  position: relative;
}

.wireframe .rectangle {
  position: absolute;
  top: 51px;
  left: 77px;
  width: 1288px;
  height: 155px;
  background-color: #f8f1f6;
  border-radius: 25px;
}

.wireframe .text-wrapper {
  position: absolute;
  top: 119px;
  left: 674px;
  width: 99px;
  font-family: "IBM Plex Serif-Bold", Helvetica;
  font-weight: 700;
  color: #6d2161;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.wireframe .div {
  position: absolute;
  top: 117px;
  left: 829px;
  width: 92px;
  font-family: "IBM Plex Serif-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.wireframe .text-wrapper-2 {
  position: absolute;
  top: 119px;
  left: 984px;
  width: 103px;
  font-family: "IBM Plex Serif-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.wireframe .text-wrapper-3 {
  position: absolute;
  top: 64px;
  left: 176px;
  width: 400px;
  text-shadow: 4px 6px 4px #00000040;
  font-family: "IBM Plex Serif-Regular", Helvetica;
  font-weight: 400;
  color: #95006f;
  font-size: 96px;
  letter-spacing: 0;
  line-height: normal;
}

.wireframe .text-wrapper-4 {
  top: 117px;
  left: 1150px;
  width: 117px;
  font-family: "IBM Plex Serif-Regular", Helvetica;
  font-size: 32px;
  position: absolute;
  font-weight: 400;
  color: #000000;
  letter-spacing: 0;
  line-height: normal;
}

.wireframe .fig-front {
  position: absolute;
  top: 252px;
  left: 91px;
  width: 614px;
  height: 729px;
  aspect-ratio: 0.84;
  object-fit: cover;
}

.wireframe .rectangle-2 {
  position: absolute;
  top: 252px;
  left: 773px;
  width: 592px;
  height: 717px;
  background-color: #9e389d;
  border-radius: 25px;
  border: 1px solid;
  border-color: #000000;
}

.wireframe .rectangle-3 {
  position: absolute;
  top: 644px;
  left: 900px;
  width: 337px;
  height: 78px;
  background-color: #fffdfd;
  border-radius: 26px;
}

.wireframe .text-wrapper-5 {
  position: absolute;
  top: 663px;
  left: 1025px;
  width: 127px;
  font-family: "Judson-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 40px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.wireframe .rectangle-4 {
  position: absolute;
  top: 799px;
  left: 900px;
  width: 337px;
  height: 78px;
  background-color: #fffdfd;
  border-radius: 26px;
}

.wireframe .text-wrapper-6 {
  top: 815px;
  left: 988px;
  font-family: "Judson-Regular", Helvetica;
  font-size: 40px;
  white-space: nowrap;
  position: absolute;
  font-weight: 400;
  color: #000000;
  letter-spacing: 0;
  line-height: normal;
}

.wireframe .event {
  position: absolute;
  top: 265px;
  left: 801px;
  width: 536px;
  height: 368px;
  aspect-ratio: 1.46;
  object-fit: cover;
}
About
index.html

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="desktop" ><div class="rectangle" ></div>
<div class="text-wrapper" >Home</div>
<div class="div" >About</div>
<div class="text-wrapper-2" >Events</div>
<div class="text-wrapper-3" >vibrance</div>
<div class="text-wrapper-4" >Contact</div>
<p class="where-talent-meets" ><span class="span" >Where Talent Meets Celebration!<br/></span>
<span class="text-wrapper-5" >Welcome to VIBRANZA 2026, our college cultural fest! It is a celebration of creativity,<br/>talent, culture and togetherness. VIBRANZA provides an exciting platform for students<br/>to showcase their abilities, explore new interests and create unforgettable memories.<br/></span>
<span class="text-wrapper-6" >Our Story<br/></span>
<span class="text-wrapper-5" >VIBRANZA is more than just a cultural festival. It is a place where students come<br/>together to express themselves, share ideas, discover talents and celebrate their <br/>passion. From energetic dance performances to exciting competitions, <br/>every event brings something special.</span></p>
<p class="p" >Come with your talent, bring your energy and create memories that last forever.</p>
<p class="text-wrapper-7" >Be a Part of the Celebration!</p>
<div class="rectangle-2" ></div>
<div class="text-wrapper-8" >EXPLORE EVENTS</div></div>
</body>
</html>
globals.css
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
/* @FONTWARNING[{"type": "restricted", "family": "IBM Plex Serif-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "IBM Plex Serif-Regular";
  src: local("IBM Plex Serif-Regular");
}
/* @FONTWARNING[{"type": "restricted", "family": "IBM Plex Serif-SemiBold", "weight": "600", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "IBM Plex Serif-SemiBold";
  src: local("IBM Plex Serif-SemiBold");
}
/* @FONTWARNING[{"type": "restricted", "family": "IBM Plex Serif-Bold", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "IBM Plex Serif-Bold";
  src: local("IBM Plex Serif-Bold");
}
/* @FONTWARNING[{"type": "restricted", "family": "Kings-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Kings-Regular";
  src: local("Kings-Regular");
}
style.css
.desktop {
  background-color: #f7c2f1;
  width: 100%;
  min-width: 1440px;
  min-height: 1024px;
  position: relative;
}

.desktop .rectangle {
  position: absolute;
  top: 41px;
  left: 73px;
  width: 1316px;
  height: 158px;
  background-color: #f8f1f6;
  border-radius: 25px;
}

.desktop .text-wrapper {
  position: absolute;
  top: 98px;
  left: 684px;
  width: 93px;
  font-family: "IBM Plex Serif-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.desktop .div {
  position: absolute;
  top: 96px;
  left: 841px;
  width: 94px;
  font-family: "IBM Plex Serif-SemiBold", Helvetica;
  font-weight: 600;
  color: #6d2161;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.desktop .text-wrapper-2 {
  position: absolute;
  top: 98px;
  left: 999px;
  width: 123px;
  font-family: "IBM Plex Serif-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.desktop .text-wrapper-3 {
  position: absolute;
  top: 42px;
  left: 175px;
  width: 408px;
  text-shadow: 4px 6px 4px #00000040;
  font-family: "IBM Plex Serif-Regular", Helvetica;
  font-weight: 400;
  color: #95006f;
  font-size: 96px;
  letter-spacing: 0;
  line-height: normal;
}

.desktop .text-wrapper-4 {
  position: absolute;
  top: 96px;
  left: 1169px;
  width: 119px;
  font-family: "IBM Plex Serif-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.desktop .where-talent-meets {
  position: absolute;
  top: 283px;
  left: 83px;
  font-family: "IBM Plex Serif-Bold", Helvetica;
  font-weight: 400;
  color: #610157;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.desktop .span {
  font-weight: 700;
}

.desktop .text-wrapper-5 {
  font-family: "IBM Plex Serif-Regular", Helvetica;
}

.desktop .text-wrapper-6 {
  font-weight: 700;
  font-size: 36px;
}

.desktop .p {
  position: absolute;
  top: 812px;
  left: 268px;
  width: 952px;
  font-family: "IBM Plex Serif-Bold", Helvetica;
  font-weight: 700;
  color: #000000;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.desktop .text-wrapper-7 {
  position: absolute;
  top: 748px;
  left: 510px;
  font-family: "IBM Plex Serif-Bold", Helvetica;
  font-weight: 700;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.desktop .rectangle-2 {
  position: absolute;
  top: 898px;
  left: 167px;
  width: 1154px;
  height: 72px;
  background-color: #6d2161;
  border-radius: 15px;
}

.desktop .text-wrapper-8 {
  position: absolute;
  top: 913px;
  left: 615px;
  font-family: "Kings-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}
Events
  index.html

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="label" ><div class="text-wrapper" >Events</div></div>
</body>
</html>
globals.css


```


## OUTPUT:
<img width="1920" height="1080" alt="Screenshot (14)" src="https://github.com/user-attachments/assets/2ae75847-68ba-4d4f-bd98-6ee0fad643ec" />
<img width="1920" height="1080" alt="Screenshot (13)" src="https://github.com/user-attachments/assets/0c2f5ae3-0923-4147-99f4-0f29889456dd" />
<img width="1920" height="1080" alt="Screenshot (15)" src="https://github.com/user-attachments/assets/a26896b8-8b73-4dd3-bcb9-dbd9180f33ab" />



## RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
