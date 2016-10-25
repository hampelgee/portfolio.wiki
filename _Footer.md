<!DOCTYPE html>
<html>
<head>
<meta name="description" content="Óra">
  <link href="https://fonts.googleapis.com/css?family=Bungee+Hairline" rel="stylesheet">   <meta charset="utf-8">
  <meta name="viewport" content="width=device-width">
  <title>Óra</title>
<style id="jsbin-css">
* { margin: 0; padding: 0; }
html, body {
  height: 100%;
}

#clock {
  text-align: center;
  position: relative;
  top:50%;
  font-family: 'Bungee Hairline', cursive;
  font-size: 80px;
  margin-top: -40px;
}

</style>
</head>
<body>
<div id="clock">12:13:14</div>
<script id="jsbin-javascript">
function colorClock(){
var date = new Date();
var hours = date.getHours();
var minutes = date.getMinutes();
var seconds = date.getSeconds();
if (seconds < 10) {
  seconds = '0' + seconds;
}
if (minutes < 10) {
  minutes = '0' + minutes;
}
if (hours < 10) {
  hours = '0' + hours;
}
var clockFace = hours + ':' + minutes + ':' + seconds;
var hexColor = '#' + hours + minutes + seconds;
var hexColorFont = '#' +  seconds + 'a0' + minutes;
  
document.getElementById('clock').innerHTML = clockFace;
 setTimeout(function() {
    colorClock();
     }, 1000);
document.body.style.background = hexColor;
document.body.style.color = hexColorFont;
  
}
colorClock();

</script>
</body>
</html>