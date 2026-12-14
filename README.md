
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ARENA X | Esports</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#090d17;color:white;font-family:Arial,sans-serif}
header{padding:20px;background:#111827;display:flex;justify-content:space-between;align-items:center}
.logo{font-size:23px;font-weight:900;color:#00e5a0}
nav a{color:#bbb;text-decoration:none;margin-left:12px;font-size:13px}
.hero{text-align:center;padding:55px 20px;background:linear-gradient(140deg,#122d39,#101326)}
.hero h1{font-size:38px;margin:10px}
.hero span{color:#00e5a0}
.hero p{color:#b7c4d4}
button{background:#00e5a0;color:#06120e;border:0;padding:12px 18px;border-radius:7px;font-weight:bold;cursor:pointer}
section{padding:25px 16px}
h2{font-size:21px}
.games,.tournaments{display:grid;grid-template-columns:repeat(2,1fr);gap:12px}
.card{background:#151e2d;padding:16px;border:1px solid #273448;border-radius:12px}
.card h3{margin:8px 0}
.card p{color:#aab6c7;font-size:13px}
.tag{color:#00e5a0;font-size:12px}
select,input{width:100%;padding:13px;margin:7px 0;background:#111827;border:1px solid #344256;color:white;border-radius:7px}
.form{background:#151e2d;padding:18px;border-radius:12px}
.form button{width:100%;margin-top:10px}
footer{text-align:center;padding:25px;color:#8492a6;font-size:12px}
@media(max-width:380px){.games,.tournaments{grid-template-columns:1fr}}
</style>
</head>
<body>

<header>
<div class="logo">ARENA X</div>
<nav>
<a href="#games">Games</a>
<a href="#matches">Tournaments</a>
<a href="#join">Join</a>
</nav>
</header>

<div class="hero">
<p>WELCOME TO THE BATTLEFIELD</p>
<h1>PLAY. COMPETE.<br><span>DOMINATE.</span></h1>
<p>Your next esports victory starts here.</p>
<button onclick="document.getElementById('matches').scrollIntoView()">Explore tournaments</button>
</div>

<section id="games">
<h2>🎮 Choose your game</h2>
<div class="games">
<div class="card"><h3>🎯 COD Mobile</h3><p>Mobile warfare tournaments</p></div>
<div class="card"><h3>🔥 Blood Strike</h3><p>Fast-paced battle royale</p></div>
<div class="card"><h3>🪖 PUBG Mobile</h3><p>Battle royale competition</p></div>
</div>
</section>

<section id="matches">
<h2>🏆 Available tournaments</h2>
<div class="tournaments">
<div class="card">
<span class="tag">COD MOBILE</span>
<h3>1v1 Showdown</h3>
<p>Format: Solo</p>
<p>Entry: FREE</p>
<p>Prize: Practice leaderboard</p>
<button onclick="join('COD Mobile 1v1')">Join tournament</button>
</div>
<div class="card">
<span class="tag">BLOOD STRIKE</span>
<h3>2v2 Battle</h3>
<p>Format: Duo</p>
<p>Entry: FREE</p>
<p>Prize: Practice leaderboard</p>
<button onclick="join('Blood Strike 2v2')">Join tournament</button>
</div>
<div class="card">
<span class="tag">PUBG MOBILE</span>
<h3>Squad Clash</h3>
<p>Format: Squad</p>
<p>Entry: FREE</p>
<p>Prize: Practice leaderboard</p>
<button onclick="join('PUBG Mobile Squad')">Join tournament</button>
</div>
<div class="card">
<span class="tag">COD MOBILE</span>
<h3>2v2 Arena</h3>
<p>Format: Duo</p>
<p>Entry: FREE</p>
<p>Prize: Practice leaderboard</p>
<button onclick="join('COD Mobile 2v2')">Join tournament</button>
</div>
</div>
</section>

<section id="join">
<h2>⚡ Player registration</h2>
<div class="form">
<input id="player" placeholder="Your player name">
<input id="gameid" placeholder="Your in-game ID">
<select id="game">
<option>COD Mobile</option>
<option>Blood Strike</option>
<option>PUBG Mobile</option>
</select>
<select id="format">
<option>1v1</option>
<option>2v2</option>
<option>Squads</option>
</select>
<button onclick="register()">Register player</button>
<p id="message"></p>
</div>
</section>

<section>
<h2>📋 Player leaderboard</h2>
<div class="card" id="leaderboard">
<p>No players registered yet.</p>
</div>
</section>

<footer>
ARENA X ESPORTS<br>
Free-entry prototype. No cash betting or deposits.<br>
© 2026 ARENA X
</footer>

<script>
let selected="";
let players=[];
function join(name){
selected=name;
document.getElementById('join').scrollIntoView();
document.getElementById('message').textContent="Selected: "+name;
}
function register(){
let name=document.getElementById('player').value.trim();
let id=document.getElementById('gameid').value.trim();
let game=document.getElementById('game').value;
let format=document.getElementById('format').value;
if(!name||!id){
alert("Enter your player name and game ID.");
return;
}
players.push({name,id,game,format});
document.getElementById('leaderboard').innerHTML=players.map((p,i)=>
"<p>"+(i+1)+". "+p.name+" — "+p.game+" ("+p.format+")</p>"
).join("");
document.getElementById('message').textContent="Registration successful!";
document.getElementById('player').value="";
document.getElementById('gameid').value="";
}
</script>
</body>
</html>
