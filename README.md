# Ex08 Event Registration Web Application
## Date:18-12-2026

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
```

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="iphone-pro" ><img class="image" src="img/image-1.png" />
<div class="rectangle" ></div>
<div class="text-wrapper" >USERNAME</div>
<div class="div" ></div>
<div class="text-wrapper-2" >PASSWORD</div>
<div class="rectangle-2" ></div>
<div class="text-wrapper-3" >Forget Password?</div>
<div class="rectangle-3" ></div>
<div class="text-wrapper-4" >LOGIN</div></div>
</body>
</html>

.iphone-pro {
  background-image: url(./img/iphone-18-pro-1.png);
  background-size: cover;
  background-position: 50% 50%;
  width: 100%;
  min-width: 402px;
  min-height: 874px;
  position: relative;
}

.iphone-pro .image {
  position: absolute;
  top: 11px;
  left: 0;
  width: 402px;
  height: 84px;
  aspect-ratio: 4.97;
  object-fit: cover;
}

.iphone-pro .rectangle {
  position: absolute;
  top: 120px;
  left: 15px;
  width: 372px;
  height: 331px;
  background-color: #ffffff;
  opacity: 0.55;
}

.iphone-pro .text-wrapper {
  position: absolute;
  top: 153px;
  left: 35px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #000000;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro .div {
  position: absolute;
  top: 182px;
  left: 35px;
  width: 270px;
  height: 50px;
  background-color: #d9d9d9;
  opacity: 0.85;
}

.iphone-pro .text-wrapper-2 {
  position: absolute;
  top: 257px;
  left: 35px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #000000;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro .rectangle-2 {
  position: absolute;
  top: 290px;
  left: 35px;
  width: 270px;
  height: 50px;
  background-color: #d9d9d9;
  opacity: 0.85;
}

.iphone-pro .text-wrapper-3 {
  position: absolute;
  top: 344px;
  left: 34px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 16px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.iphone-pro .rectangle-3 {
  position: absolute;
  top: 396px;
  left: 137px;
  width: 128px;
  height: 37px;
  background-color: #fceb02;
}

.iphone-pro .text-wrapper-4 {
  position: absolute;
  top: 405px;
  left: 170px;
  width: 108px;
  font-family: "Inter-ExtraBold", Helvetica;
  font-weight: 800;
  color: #000000;
  font-size: 20px;
  letter-spacing: 0;
  line-height: normal;
}


    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="styleguide.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="iphone-pro" ><div class="rectangle" ></div>
<div class="text-wrapper" >SPORTS DAY EVENT</div>
<div class="div" ></div>
<p class="energetic" ><span class="span" >Energetic &amp; Competitive<br/>Victory Rush<br/>Adrenaline Dash<br/>Quest for Glory<br/>Thunder Track<br/>PowerPlay Meet<br/>Inspiring &amp; Classic<br/></span>
<a href="https://www.google.com/search?q=Rise+and+Run" target="_blank" rel="noopener noreferrer"><span class="text-wrapper-2" >Rise and Run<br/></span></a>
<a href="https://www.google.com/search?q=Endurance+Odyssey" target="_blank" rel="noopener noreferrer"><span class="text-wrapper-2" >Endurance Odyssey<br/></span></a>
<a href="https://www.google.com/search?q=Annual+Sports+Meet" target="_blank" rel="noopener noreferrer"><span class="text-wrapper-2" >Annual Sports Meet<br/></span></a>
<a href="https://www.google.com/search?q=Spirit+of+Sports" target="_blank" rel="noopener noreferrer"><span class="text-wrapper-2" >Spirit of Sports<br/></span></a>
<a href="https://www.google.com/search?q=Field+Force" target="_blank" rel="noopener noreferrer"><span class="text-wrapper-2" >Field Force<br/></span></a>
<span class="span" >Fun &amp; Lighthearted<br/></span>
<a href="https://www.google.com/search?q=Run+Like+You+Stole+Something" target="_blank" rel="noopener noreferrer"><span class="text-wrapper-2" >Run Like You Stole Something<br/></span></a>
<a href="https://www.google.com/search?q=Legends+in+the+Making" target="_blank" rel="noopener noreferrer"><span class="text-wrapper-2" >Legends in the Making<br/></span></a>
<a href="https://www.google.com/search?q=The+Fast+%26+Furious+Fest" target="_blank" rel="noopener noreferrer"><span class="text-wrapper-2" >The Fast &amp; Furious Fest<br/></span></a>
<a href="https://www.google.com/search?q=We+Got+This%21+%28Maybe%29" target="_blank" rel="noopener noreferrer"><span class="text-wrapper-2" >We Got This! (Maybe)</span></a></p></div>
</body>
</html>

.iphone-pro {
  overflow: hidden;
  background-image: url(./img/iphone-18-pro-2.png);
  background-size: cover;
  background-position: 50% 50%;
  width: 100%;
  min-width: 402px;
  min-height: 874px;
  position: relative;
}

.iphone-pro .rectangle {
  top: 63px;
  height: 63px;
  opacity: 0.61;
  position: absolute;
  left: 24px;
  width: 353px;
  background-color: var(--color-icon-default-tertiary);
}

.iphone-pro .text-wrapper {
  position: absolute;
  top: 70px;
  left: 49px;
  width: 396px;
  transform: rotate(-0.1deg);
  font-family: "Bakbak One-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro .div {
  top: 178px;
  height: 590px;
  opacity: 0.73;
  position: absolute;
  left: 24px;
  width: 353px;
  background-color: var(--color-icon-default-tertiary);
}

.iphone-pro .energetic {
  position: absolute;
  top: 211px;
  left: 49px;
  width: 367px;
  font-family: "Albert Sans-ExtraBold", Helvetica;
  font-weight: 800;
  color: #000000;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro .span {
  font-family: "Albert Sans-ExtraBold", Helvetica;
  font-weight: 800;
  color: #000000;
  font-size: 24px;
  letter-spacing: 0;
}

.iphone-pro .text-wrapper-2 {
  text-decoration: underline;
}



    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="styleguide.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="iphone-pro" ><div class="rectangle" ></div>
<div class="text-wrapper" >EVENT REGISTRATION FORM</div>
<div class="div" >FULL NAME</div>
<div class="rectangle-2" ></div>
<div class="text-wrapper-2" >GENDER</div>
<div class="rectangle-3" ></div>
<div class="text-wrapper-3" >AGE</div>
<div class="rectangle-4" ></div>
<div class="text-wrapper-4" >REGISTER NO</div>
<div class="rectangle-5" ></div>
<div class="text-wrapper-5" >DEPARTMENT</div>
<div class="rectangle-6" ></div>
<div class="text-wrapper-6" >MOBILE NO</div>
<div class="rectangle-7" ></div>
<div class="rectangle-8" ></div>
<div class="text-wrapper-7" >EVENTS TO REGISTER</div>
<div class="rectangle-9" ></div>
<div class="rectangle-10" ></div>
<div class="text-wrapper-8" >REGISTER</div></div>
</body>
</html>


```


## OUTPUT:
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/f5862a2e-82ba-4e55-8a93-336c6cec8343" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/d2c5cd26-2c3d-4440-b72a-2b2ff881cf01" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/3a2795e3-2d19-4d4a-b3d8-b61c070ba7a3" />





## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
