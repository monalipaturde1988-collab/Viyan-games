
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Viyan Games</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;background:#101426;color:white;
 font-family:Arial,sans-serif;text-align:center;
}
header{padding:20px;background:#19213c}
h1{color:#65d9ff;font-size:38px}
h2{font-size:28px}
button{
 background:#253b65;color:white;border:2px solid #65d9ff;
 border-radius:12px;padding:18px;margin:7px;
 font-size:20px;cursor:pointer;
}
button:focus{outline:4px solid white;transform:scale(1.06)}
.screen{padding:25px}
#board{
 display:grid;grid-template-columns:repeat(3,100px);
 justify-content:center;gap:8px;margin:25px auto;
}
.cell{
 width:100px;height:100px;font-size:45px;
 background:#202d50;
}
#status{font-size:24px;color:#65d9ff}
</style>
</head>
<body>
<header>
<h1>🎮 VIYAN GAMES</h1>
<p>YOUR TV GAMING ZONE</p>
</header>

<main class="screen">
<section id="home">
<h2>Choose Your Game</h2>
<button onclick="startGame()">⭕ Tic-Tac-Toe</button>
</section>

<section id="game" hidden>
<h2>Tic-Tac-Toe</h2>
<p id="status">Player X's turn</p>
<div id="board"></div>
<button onclick="resetGame()">🔄 Restart</button>
<button onclick="goHome()">🏠 Home</button>
</section>
</main>

<script>
let cells=Array(9).fill("");
let player="X";
let active=true;

function startGame(){
 document.getElementById("home").hidden=true;
 document.getElementById("game").hidden=false;
 resetGame();
}
function draw(){
 const board=document.getElementById("board");
 board.innerHTML="";
 cells.forEach((value,i)=>{
  let b=document.createElement("button");
  b.className="cell";
  b.textContent=value;
  b.setAttribute("aria-label","Square "+(i+1)+" "+(value||"empty"));
  b.onclick=()=>play(i);
  board.appendChild(b);
 });
}
function play(i){
 if(!active||cells[i])return;
 cells[i]=player;
 let wins=[
 [0,1,2],[3,4,5],[6,7,8],
 [0,3,6],[1,4,7],[2,5,8],
 [0,4,8],[2,4,6]
 ];
 let winner=wins.some(line=>line.every(n=>cells[n]===player));
 if(winner){
  document.getElementById("status").textContent="Player "+player+" wins!";
  active=false;
 }else if(cells.every(Boolean)){
  document.getElementById("status").textContent="It's a draw!";
  active=false;
 }else{
  player=player==="X"?"O":"X";
  document.getElementById("status").textContent="Player "+player+"'s turn";
 }
 draw();
}
function resetGame(){
 cells=Array(9).fill("");
 player="X";active=true;
 document.getElementById("status").textContent="Player X's turn";
 draw();
}
function goHome(){
 document.getElementById("game").hidden=true;
 document.getElementById("home").hidden=false;
}
</script>
</body>
</html>
