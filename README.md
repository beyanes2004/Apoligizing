
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For My Girl 🖤</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;min-height:100vh;
 display:flex;justify-content:center;align-items:center;
 background:radial-gradient(circle at top,#42151f,#090608 70%);
 color:white;font-family:Georgia,serif;text-align:center;
 overflow:hidden;
}
.card{
 width:88%;max-width:400px;padding:35px 24px;
 background:#130b0e;border:1px solid #743343;
 border-radius:22px;box-shadow:0 0 35px #7b203b44;
}
h1{color:#e8b9c3;font-size:29px}
p{color:#ddcbd0;line-height:1.9;font-size:17px}
button{
 margin-top:20px;padding:13px 25px;
 border:1px solid #b56a7a;border-radius:30px;
 background:#70243a;color:white;font-size:15px;
}
.heart{
 position:fixed;bottom:-30px;color:#b84d68;
 animation:float 7s linear forwards;pointer-events:none;
}
@keyframes float{
 to{transform:translateY(-110vh) rotate(360deg);opacity:0}
}
</style>
</head>
<body>

<div class="card" id="first">
 <div style="font-size:45px">🥀</div>
 <h1>Hey babe...</h1>
 <p>I have a little something for you.</p>
 <button onclick="openLetter()">Open me, baby 🖤</button>
</div>

<div class="card" id="second" style="display:none">
 <div style="font-size:40px">🖤</div>
 <h1>My pretty girl</h1>
 <p>
 I'm just in a bad mood babe 😭<br><br>
 Smhili w I love u soo much.<br>
 W elabali z3fti, I'm sorry mnbghich ki tz3fi.<br><br>
 Nti endi kolchi.
 </p>
 <button onclick="love()">I love you babe 🖤</button>
 <p id="last" style="display:none;color:#e8b9c3">
 And I always will. My pretty girl. 🥹❤️
 </p>
</div>

<script>
function openLetter(){
 document.getElementById("first").style.display="none";
 document.getElementById("second").style.display="block";
}
function love(){
 document.getElementById("last").style.display="block";
}
setInterval(()=>{
 let h=document.createElement("div");
 h.className="heart";
 h.innerHTML="♥";
 h.style.left=Math.random()*100+"vw";
 h.style.fontSize=(12+Math.random()*18)+"px";
 document.body.appendChild(h);
 setTimeout(()=>h.remove(),7000);
},700);
</script>
</body>
</html>
