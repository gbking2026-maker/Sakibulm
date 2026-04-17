<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Smooth Corner - Round Image Corners Online</title>

<meta name="description" content="Round image corners online instantly with Smooth Corner. Free PNG transparent download tool.">
<meta name="keywords" content="round image, smooth corner, png transparent, image editor online">

<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:sans-serif;}

body{
background:linear-gradient(135deg,#ff00cc,#3333ff);
color:#fff;
min-height:100vh;
display:flex;
flex-direction:column;
align-items:center;
}

header{
padding:20px;
font-size:26px;
font-weight:bold;
}

.container{
background:rgba(255,255,255,0.1);
backdrop-filter:blur(15px);
padding:20px;
border-radius:20px;
width:90%;
max-width:400px;
text-align:center;
box-shadow:0 0 20px rgba(0,0,0,0.3);
}

input[type="file"],input[type="range"]{
width:100%;
margin:10px 0;
}

canvas{
width:100%;
margin-top:10px;
}

button{
margin-top:15px;
padding:12px;
width:100%;
border:none;
border-radius:10px;
background:linear-gradient(45deg,#ff0066,#6600ff);
color:#fff;
font-size:16px;
cursor:pointer;
transition:.3s;
}

button:hover{
transform:scale(1.05);
}

.ad-box{
margin:20px 0;
width:100%;
text-align:center;
}

footer{
margin-top:auto;
padding:10px;
font-size:12px;
}
</style>
</head>

<body>

<header>✨ Smooth Corner</header>

<!-- ✅ Native Banner Ad -->
<div class="ad-box">
<script async="async" data-cfasync="false" src="//pl24016660.profitableratecpm.com/3848e7f2686c7038fe4b335f92382cc7/invoke.js"></script>
<div id="container-3848e7f2686c7038fe4b335f92382cc7"></div>
</div>

<div class="container">
<h3>Upload Image</h3>

<input type="file" id="upload">

<label>Corner Radius: <span id="value">20</span>px</label>
<input type="range" id="radius" min="0" max="200" value="20">

<canvas id="canvas"></canvas>

<button onclick="downloadImage()">Download PNG</button>
</div>

<!-- ✅ Social Bar Ad -->
<script type="text/javascript" src="//pl24015984.profitableratecpm.com/3d/22/66/3d2266e43a6da3e91f73b207ed4a439d.js"></script>

<footer>© 2026 Smooth Corner</footer>

<script>
const upload = document.getElementById("upload");
const canvas = document.getElementById("canvas");
const ctx = canvas.getContext("2d");
const radiusSlider = document.getElementById("radius");
const valueText = document.getElementById("value");

let img = new Image();

upload.addEventListener("change", e=>{
const file = e.target.files[0];
if(!file) return;

const reader = new FileReader();
reader.onload = ev=>{
img.onload = drawImage;
img.src = ev.target.result;
};
reader.readAsDataURL(file);
});

radiusSlider.addEventListener("input", ()=>{
valueText.innerText = radiusSlider.value;
drawImage();
});

function drawImage(){
if(!img.src) return;

const w = img.width;
const h = img.height;

canvas.width = w;
canvas.height = h;

ctx.clearRect(0,0,w,h);

let r = Math.min(radiusSlider.value,w/2,h/2);

ctx.save();

ctx.beginPath();
ctx.moveTo(r,0);
ctx.lineTo(w-r,0);
ctx.quadraticCurveTo(w,0,w,r);
ctx.lineTo(w,h-r);
ctx.quadraticCurveTo(w,h,w-r,h);
ctx.lineTo(r,h);
ctx.quadraticCurveTo(0,h,0,h-r);
ctx.lineTo(0,r);
ctx.quadraticCurveTo(0,0,r,0);
ctx.closePath();

ctx.clip();
ctx.drawImage(img,0,0,w,h);

ctx.restore();
}

function downloadImage(){
const link=document.createElement("a");
link.download="smooth-corner.png";
link.href=canvas.toDataURL("image/png");
link.click();
}
</script>

</body>
</html>
