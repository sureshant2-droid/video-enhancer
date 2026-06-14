# video-enhancer
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Free Video Enhancer</title>

<style>
body{
    font-family: Arial, sans-serif;
    background:#111;
    color:white;
    text-align:center;
    padding:20px;
}

.container{
    max-width:900px;
    margin:auto;
}

video{
    width:100%;
    max-height:500px;
    border-radius:10px;
    margin-top:20px;
}

.controls{
    margin-top:20px;
}

.control{
    margin:15px 0;
}

input[type="range"]{
    width:300px;
}
</style>
</head>
<body>

<div class="container">
    <h1>AI Video Enhancer</h1>

    <input type="file" id="upload" accept="video/*">

    <video id="video" controls></video>

    <div class="controls">

        <div class="control">
            Brightness
            <input type="range" id="brightness" min="50" max="200" value="100">
        </div>

        <div class="control">
            Contrast
            <input type="range" id="contrast" min="50" max="200" value="100">
        </div>

        <div class="control">
            Saturation
            <input type="range" id="saturation" min="0" max="300" value="100">
        </div>

        <div class="control">
            Sharpness
            <input type="range" id="sharpness" min="0" max="5" step="0.1" value="0">
        </div>

    </div>
</div>

<script>

const video = document.getElementById("video");

document.getElementById("upload").addEventListener("change", e=>{
    const file = e.target.files[0];
    if(file){
        video.src = URL.createObjectURL(file);
    }
});

const sliders = [
    "brightness",
    "contrast",
    "saturation",
    "sharpness"
];

sliders.forEach(id=>{
    document.getElementById(id).addEventListener("input", applyFilters);
});

function applyFilters(){

    const brightness =
      document.getElementById("brightness").value;

    const contrast =
      document.getElementById("contrast").value;

    const saturation =
      document.getElementById("saturation").value;

    const sharpness =
      document.getElementById("sharpness").value;

    video.style.filter =
      `brightness(${brightness}%)
       contrast(${contrast}%)
       saturate(${saturation}%)
       drop-shadow(0 0 ${sharpness}px white)`;
}
</script>

</body>
</html>
