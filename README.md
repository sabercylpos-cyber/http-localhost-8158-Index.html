<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>GM•PRIVATESERVER</title>

<style>

:root{
--pink:#ff0055;
--gold:#ffd700;
--bg:#050505;
}

*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Segoe UI,sans-serif;
}

body{
background:#050505;
color:white;
padding-bottom:90px;
overflow-x:hidden;
}

/* ANIMASI */

@keyframes glow{
0%{background-position:0% 50%;}
50%{background-position:100% 50%;}
100%{background-position:0% 50%;}
}

@keyframes floating{
0%{transform:translateY(0px);}
50%{transform:translateY(-6px);}
100%{transform:translateY(0px);}
}

@keyframes shine{
0%{filter:drop-shadow(0 0 5px #fff);}
50%{filter:drop-shadow(0 0 25px #ff00ff);}
100%{filter:drop-shadow(0 0 5px #00ffff);}
}

/* LOGIN */
#login-page{
height:100vh;
display:flex;
justify-content:center;
align-items:center;
padding:20px;
}

.login-box{
background:#111;
padding:25px;
border-radius:25px;
width:100%;
max-width:350px;
border:1px solid #333;
}

.logo{
font-size:32px;
font-weight:bold;
text-align:center;
margin-bottom:15px;
background:linear-gradient(
45deg,
#ff00ff,
#00ffff,
#ff0000,
#ffff00
);
background-size:400% 400%;
-webkit-background-clip:text;
-webkit-text-fill-color:transparent;
animation:glow 3s linear infinite;
}

.top-logo{
width:120px;
display:block;
margin:auto;
animation:
floating 2s infinite,
shine 2s infinite;
}

input{
width:100%;
padding:14px;
margin-top:10px;
border:none;
border-radius:14px;
background:#000;
color:white;
border:1px solid #333;
outline:none;
}

button{
cursor:pointer;
}

.btn{
width:100%;
padding:14px;
margin-top:12px;
border:none;
border-radius:14px;
font-weight:bold;
background:var(--pink);
color:white;
}

/* MAIN */

#main-page{
display:none;
}

header{
background:#000;
padding:15px;
display:flex;
justify-content:space-between;
align-items:center;
border-bottom:2px solid var(--pink);
position:sticky;
top:0;
z-index:99;
}

.card{
background:#111;
margin:15px;
padding:15px;
border-radius:20px;
border:1px solid #222;
}

.menu{
display:flex;
flex-wrap:wrap;
justify-content:center;
gap:10px;
margin:15px;
}

.menu button{
background:#111;
border:none;
color:white;
padding:12px 15px;
border-radius:14px;
font-weight:bold;
}

/* GAME */

.game{
background:#111;
margin:15px;
padding:15px;
border-radius:20px;
border:1px solid #222;
}

.game img{
width:100%;
height:180px;
object-fit:cover;
border-radius:15px;
}

.download-btn{
background:var(--pink);
color:white;
border:none;
padding:10px 15px;
border-radius:12px;
margin-top:10px;
font-weight:bold;
}

/* SHOP */

.shop-item{
background:#0c0c0c;
padding:15px;
border-radius:15px;
margin-top:12px;
display:flex;
justify-content:space-between;
align-items:center;
}

/* NAV */

.bottom-nav{
position:fixed;
bottom:0;
left:0;
width:100%;
background:#000;
display:flex;
justify-content:space-around;
padding:12px;
border-top:1px solid #222;
z-index:999;
}

.bottom-nav button{
background:none;
border:none;
color:white;
font-size:14px;
}

/* VVIP */

.vvip{
background:linear-gradient(
45deg,
#ff00ff,
#00ffff,
#ffff00,
#ff0000
);
background-size:400% 400%;
animation:glow 2s linear infinite;
padding:6px 14px;
border-radius:14px;
font-weight:bold;
box-shadow:
0 0 15px #ff00ff,
0 0 30px #00ffff;
}

/* RANK ICON */

.rank-icon{
width:24px;
height:24px;
vertical-align:middle;
margin-right:5px;
animation:floating 2s infinite;
}

</style>
</head>

<body>

<!-- LOGIN -->

<div id="login-page">

<div class="login-box">

<img
class="top-logo"
src="https://cdn-icons-png.flaticon.com/512/616/616408.png">

<div class="logo">
GM•PRIVATE SERVER WEB
</div>

<input
id="username"
placeholder="name">

<button
class="btn"
onclick="login()">

OPEN SERVER

</button>

</div>

</div>

<!-- MAIN -->

<div id="main-page">

<header>

<div style="font-weight:bold;color:#ff0055;">
HAYABUSA-U8Z
</div>

<div onclick="location.reload()">
Logout
</div>

</header>

<!-- STATUS -->

<div class="card">

<div style="display:flex;justify-content:space-around;text-align:center;">

<div>
💰<br>
<span id="txt-point">0</span>
</div>

<div>
🏅<br>
<span id="txt-rank">Bronze</span>
</div>

<div>
👤<br>
<span id="txt-user">Guest</span>
</div>

</div>

</div>

<!-- MENU -->

<div class="menu">

<button onclick="showGames()">
🎮 GAME
</button>

<button onclick="showLeaderboard()">
🏆 LEADERBOARD
</button>

<button onclick="showShop()">
🛒 SHOP POINT
</button>

<button onclick="dailyClaim()">
🎁 CHECK-IN
</button>

<button onclick="showDailyLogin()">
📅 DAILY LOGIN
</button>

</div>

<!-- ADMIN -->

<div
id="admin-panel"
class="card"
style="display:none;">

<hr style="margin:20px 0;border-color:#222;">
<h3 style="color:#ffd700;">👑 POINT ADMIN SENDIRI</h3>

<input id="add-self-point" type="number" placeholder="Jumlah poin">
<button class="btn" onclick="addPointSelf()">
TAMBAH POINT SENDIRI
</button>

<hr style="margin:20px 0;border-color:#222;">

<h3 style="color:#ffd700;">📢 PENGUMUMAN GLOBAL</h3>

<input id="announce-text" placeholder="Tulis pengumuman...">

<button class="btn" onclick="sendAnnouncement()">
KIRIM PENGUMUMAN
</button>


<hr style="margin:20px 0;border-color:#222;">
<hr style="margin:20px 0;border-color:#222;">

<h3 style="color:#ffd700;">🎁 BUAT GIFT CODE</h3>

<input id="gift-code-create" placeholder="Kode contoh: FREE100">
<input id="gift-point-create" type="number" placeholder="Point reward">

<button class="btn" onclick="createGiftCode()">
BUAT CODE
</button>
<hr style="margin:20px 0;border-color:#222;">

<h3 style="color:#ffd700;">🎁 GIFT CODE GENERATOR</h3>

<input id="gift-code" placeholder="Kode (contoh: FREE100)">
<input id="gift-point" type="number" placeholder="Jumlah Point">

<button class="btn" onclick="createGiftCode()">
BUAT GIFT CODE
</button>

<div id="gift-list"></div>
<input id="ban-user" placeholder="username">
<button onclick="banUser()">BAN</button>
<button onclick="unbanUser()">UNBAN</button>
<button onclick="loadOnlineUsers()">REFRESH ONLINE</button>
<h3 style="color:#00d4ff;">📊 SEMUA POINT USER</h3>

<button class="btn" onclick="loadAllPoints()">
LIHAT SEMUA POINT
</button>

<div id="all-user-points"></div>
<h3 style="color:#ff5555;">🗑️ HAPUS PENGUMUMAN</h3>

<button class="btn" style="background:red;" onclick="deleteAnnouncement()">
HAPUS PENGUMUMAN
</button>
<h3 style="color:#ff5555;">🗑️ HAPUS GAME</h3>

<input id="delete-game-index" type="number" placeholder="Index Game (0,1,2...)">

<button class="btn" style="background:red;" onclick="deleteGameAdmin()">
HAPUS GAME
</button>

<h2 style="color:#ffd700;">
⚡ ADMIN PANEL
</h2>

<input id="game-name" placeholder="Nama Game">
<input id="game-image" placeholder="Link Thumbnail">
<input id="game-price" placeholder="Harga Point">
<input id="game-download" placeholder="Link Download">

<button class="btn" onclick="addGame()">
➕ TAMBAH GAME
</button>

<hr style="margin:20px 0;border-color:#222;">

<h3 style="color:#ffd700;">
BUKTI PEMBAYARAN
</h3>

<div id="payment-list"></div>

</div>

<!-- CONTENT -->

<div id="content"></div>
<br><br>

<div class="card">
  <h3>🎁 GIFT CODE</h3>

  <input id="gift-code-input" placeholder="Masukkan gift code">

  <button class="btn" onclick="useGiftCode()">
    CLAIM CODE
  </button>

</div>

<!-- NAV -->
<div class="card" style="border:1px solid #ffd700;">
        <h3 style="color:#ffd700;">📢 PENGUMUMAN</h3>
<div class="bottom-nav">
<button onclick="showGames()">
🏠 Home
</button>

<button onclick="showShop()">
🛒 Shop
</button>

<button onclick="showAccount()">
👤 Account
</button>

</div>

<script type="module">

import { initializeApp }
from "https://www.gstatic.com/firebasejs/10.12.2/firebase-app.js";

import {
getDatabase,
ref,
set,
push,
update,
get,
remove,
onValue
}
from "https://www.gstatic.com/firebasejs/10.12.2/firebase-database.js";

const firebaseConfig={

apiKey:"AIzaSyCDrXeIse-9VnOHPZzsIESjsDKCAlo8huw",

authDomain:"gmsv-969b6.firebaseapp.com",

databaseURL:"https://gmsv-969b6-default-rtdb.asia-southeast1.firebasedatabase.app",

projectId:"gmsv-969b6",

storageBucket:"gmsv-969b6.appspot.com",

messagingSenderId:"131957412270",

appId:"1:131957412270:web:5d0568eee3471ecdde783f"

};

const app=initializeApp(firebaseConfig);
const db=getDatabase(app);

const ADMINS=["rohman","admin"];

let username="";
let poin=0;
let vvip=false;
let lastClaim=0;
let isBanned=false;

/* ===================== ADMIN FUNCTIONS ===================== */

/* ONLINE USER (dummy realtime dari players) */
window.loadOnlineUsers = function () {
  onValue(ref(db, "players"), (snap) => {
    let data = snap.val();
    let html = "";

    for (let k in data) {
      html += `<div class="shop-item">🟢 ${k}</div>`;
    }

    document.getElementById("online-list").innerHTML = html;
  });
};

/* TAMBAH POINT USER */
window.addPointUser = async function () {
  let user = document.getElementById("target-user").value;
  let point = Number(document.getElementById("add-point").value);

  const snap = await get(ref(db, "players/" + user));
  if (!snap.exists()) return alert("User tidak ditemukan");

  let data = snap.val();

  await update(ref(db, "players/" + user), {
    poin: (data.poin || 0) + point
  });

  alert("Point berhasil ditambahkan");
};

/* BAN USER */
window.banUser = async function () {
  let user = document.getElementById("ban-user").value;

  await update(ref(db, "players/" + user), {
    banned: true
  });

  alert("User diban");
};

/* UNBAN USER */
window.unbanUser = async function () {
  let user = document.getElementById("ban-user").value;

  await update(ref(db, "players/" + user), {
    banned: false
  });

  alert("User di-unban");
};

/* LIHAT SEMUA POINT USER */
window.loadAllPoints = function () {
  onValue(ref(db, "players"), (snap) => {
    let data = snap.val();
    let html = "";

    for (let k in data) {
      html += `
        <div class="shop-item">
          <div>${k}</div>
          <div>${data[k].poin || 0}</div>
        </div>
      `;
    }

    document.getElementById("all-user-points").innerHTML = html;
  });
};

/* LIHAT POINT ADMIN SENDIRI */
window.loadAdminPoint = async function () {
  const snap = await get(ref(db, "players/" + username));

  if (snap.exists()) {
    document.getElementById("admin-point").innerHTML =
      snap.val().poin + " Point";
  }
};

/* HAPUS GAME (FIX VERSION) */
window.deleteGameAdmin = async function () {
  const snap = await get(ref(db, "games"));
  let data = snap.val();

  if (!data) return alert("Tidak ada game");

  let keys = Object.keys(data);

  let index = Number(document.getElementById("delete-game-index").value);

  if (index < 0 || index >= keys.length) {
    return alert("Index tidak valid");
  }

  let key = keys[index];

  await remove(ref(db, "games/" + key));

  alert("Game berhasil dihapus");
};

/* LOGIN */
window.login=async function(){
  await update(ref(db,"online/"+username), {
  time: Date.now()
});
remove(ref(db,"online/"+username));

username=
document.getElementById(
"username"
).value.trim();

if(!username){

alert("Masukkan nama!");
return;

}

const snap=
await get(
ref(db,"players/"+username)
);

if(snap.exists()){

const data=snap.val();

poin=data.poin||0;
vvip=data.vvip||false;
lastClaim=data.lastClaim||0;

}else{

await set(
ref(db,"players/"+username),
{
poin:0,
vvip:false,
lastClaim:0
}
);

}

document.getElementById(
"login-page"
).style.display="none";

document.getElementById(
"main-page"
).style.display="block";

if(
ADMINS.includes(
username.toLowerCase()
)
){

document.getElementById(
"admin-panel"
).style.display="block";

loadPayments();

}

updateUI();

showGames();

};

/* UPDATE UI */

function updateUI(){
document.getElementById("txt-rank").innerHTML =
`<span onclick="toggleRankList()" style="cursor:pointer;">
🏅 ${rank}
</span>`;
document.getElementById(
"txt-point"
).innerText=
poin.toLocaleString();

document.getElementById(
"txt-user"
).innerHTML=
vvip
? `<div class="vvip">${username}</div>`
: username;

let rank="Bronze";

if(poin>=800)rank="Silver";
if(poin>=2000)rank="Platinum";
if(poin>=6000)rank="Warrior";
if(poin>=10000)rank="Diamond";
if(poin>=50000)rank="VIP";
if(poin>=60000)rank="VIP I";
if(poin>=70000)rank="VIP II";
if(poin>=85000)rank="VIP III";
if(poin>=100000)rank="SVIP";
if(poin>=125000)rank="SVIP I";
if(poin>=150000)rank="SVIP II";
if(poin>=250000)rank="SVIP III";
if(poin>=400000)rank="SVIP IV";
if(poin>=800000)rank="ISTIMEWA";
if(poin>=2500000)rank="KING";

document.getElementById(
"txt-rank"
).innerText=rank;

}

/* SAVE */

async function saveData(){

await update(
ref(db,"players/"+username),
{
poin,
vvip,
lastClaim
}
);

}

/* DAILY */

window.dailyClaim=
async function(){

let now=Date.now();

if(now-lastClaim<86400000){

alert("Sudah check-in!");
return;

}

let bonus=100;

if(vvip){

bonus +=100;

}

poin += bonus;

lastClaim=now;

await saveData();

updateUI();

alert("+"+bonus+" Point");

};

/* SHOP */

window.showShop=function(){

document.getElementById(
"content"
).innerHTML=`

<div class="card">

<h2 style="color:#ffd700;">
🛒 SHOP POINT
</h2>

<div class="shop-item">
<div>IDR 1.000</div>
<div>20 Point</div>
</div>

<div class="shop-item">
<div>IDR 2.000</div>
<div>50 Point</div>
</div>

<div class="shop-item">
<div>IDR 5.000</div>
<div>80 Point</div>
</div>

<div class="shop-item">
<div>IDR 10.000</div>
<div>150 Point</div>
</div>

<div class="shop-item">
<div>IDR 15.000</div>
<div>300 Point</div>
</div>

<div class="shop-item">
<div>IDR 20.000</div>
<div>600 Point</div>
</div>

<div class="shop-item">
<div>IDR 50.000</div>
<div>3000 Point</div>
</div>

<div class="shop-item">
<div>IDR 100.000</div>
<div>9000 Point</div>
</div>

<hr style="margin:20px 0;border-color:#222;">

<h2 style="color:#ffd700;">
💎 BUY VVIP
</h2>

<div style="margin-top:10px;">
IDR 10.000
</div>

<ul style="margin-top:10px;padding-left:20px;">
<li>+100 point harian</li>
<li>bonus point harian +100</li>
<li>anggota vvip</li>
</ul>

<hr style="margin:20px 0;border-color:#222;">

<h3>Upload Bukti Pembayaran</h3>

<input type="file" id="payment-proof">

<button
class="btn"
onclick="sendPayment()">

BELI

</button>

</div>

`;

};

/* SEND PAYMENT */

window.sendPayment=
async function(){

await push(
ref(db,"payments"),
{
player:username,
time:new Date().toLocaleString("id-ID"),
status:"MENUNGGU ACC"
}
);

alert(
"Bukti pembayaran berhasil dikirim ke admin!"
);

};

/* LOAD PAYMENT */

function loadPayments(){

onValue(
ref(db,"payments"),
(snapshot)=>{

let data=snapshot.val();

let html="";

if(data){

for(let k in data){

let p=data[k];

html += `

<div class="shop-item">

<div>

<div>${p.player}</div>

<div style="font-size:12px;color:#999;">
${p.time}
</div>

</div>

<button
onclick="accPayment('${k}','${p.player}')"
style="
background:#00aa55;
border:none;
padding:10px;
border-radius:10px;
color:white;
">

ACC

</button>

</div>

`;

}

}

document.getElementById(
"payment-list"
).innerHTML=html;

});

}

/* ACC PAYMENT */

window.accPayment=
async function(id,player){

const snap=
await get(
ref(db,"players/"+player)
);

if(!snap.exists())return;

const data=snap.val();

await update(
ref(db,"players/"+player),
{
poin:(data.poin||0)+150
}
);

await remove(
ref(db,"payments/"+id)
);

alert("Payment berhasil di ACC!");

};

/* ADD GAME */

window.addGame=
async function(){

let game={

name:
document.getElementById(
"game-name"
).value,

image:
document.getElementById(
"game-image"
).value,

price:
document.getElementById(
"game-price"
).value,

download:
document.getElementById(
"game-download"
).value

};

await push(
ref(db,"games"),
game
);

alert("Game ditambahkan!");

};

/* SHOW GAMES */
let rankListBox = `
let html = rankListBox;
<div id="rank-box" class="card" style="display:none;">
<h3 style="color:#ffd700;">🏆 DAFTAR RANK</h3>

<div>Bronze (0+)</div>
<div>Silver (800+)</div>
<div>Platinum (2000+)</div>
<div>Warrior (6000+)</div>
<div>Diamond (10000+)</div>
<div>VIP (50000+)</div>
<div>SVIP (100000+)</div>
<div>KING (2500000+)</div>

</div>
`;

window.showGames=function(){
  onValue(ref(db, "announcement"), (snap) => {
  let data = snap.val();

  if (data) {
    document.getElementById("content").innerHTML = `
      <div class="card" style="border:1px solid #ffd700;">
        <h3 style="color:#ffd700;">📢 PENGUMUMAN</h3>
        <p style="margin-top:10px;">${data.text}</p>
        <small style="color:#aaa;">oleh ${data.from}</small>
      </div>
    ` + document.getElementById("content").innerHTML;
  }
});

onValue(
ref(db,"games"),
(snapshot)=>{

let data=snapshot.val();

let html="";

if(data){

for(let k in data){

let g=data[k];

html += `

<div class="game">

<img src="${g.image}">

<h2 style="margin-top:10px;">
${g.name}
</h2>

<div style="
margin-top:8px;
color:#ffd700;
">

💰 ${g.price} Point

</div>

<button
class="download-btn"
onclick="downloadGame(${g.price},'${g.download}')">

📥 DOWNLOAD

</button>

</div>

`;

}

}

document.getElementById(
"content"
).innerHTML=html;

});

};

/* DOWNLOAD */

window.downloadGame=
async function(price,link){

if(poin<price){

alert("Point tidak cukup!");
return;

}

poin -= Number(price);

await saveData();

updateUI();

window.open(
link,
"_blank"
);

};

/* ACCOUNT */

window.showAccount=function(){

document.getElementById(
"content"
).innerHTML=`

<div class="card">
<hr style="margin:20px 0;border-color:#222;">

<h3>🎁 REDEEM GIFT CODE</h3>

<input id="redeem-code" placeholder="Masukkan kode">

<button class="btn" onclick="redeemGiftCode()">
CLAIM
</button>

<h2>👤 ACCOUNT</h2>

<br>

<div>Nama : ${username}</div>

<br>

<div>Point : ${poin}</div>

<br>

<div>Status :
${vvip?"VVIP":"FREE"}
</div>

</div>

`;

};

/* LEADERBOARD */

window.showLeaderboard=function(){
  window.showLeaderboard=function(){

onValue(ref(db,"players"),(snapshot)=>{

let data=snapshot.val();
let arr=[];

for(let k in data){
if(ADMINS.includes(k.toLowerCase())) continue;

arr.push({
name:k,
poin:data[k].poin||0
});
}

arr.sort((a,b)=>b.poin-a.poin);

let html=`<div class="card"><h2>🏆 LEADERBOARD</h2>`;

arr.forEach((u,i)=>{
html+=`
<div class="shop-item">
<div>${i+1}. ${u.name}</div>
<div>${u.poin}</div>
</div>`;
});

html+=`</div>`;

document.getElementById("content").innerHTML=html;

});

};
onValue(
ref(db,"players"),
(snapshot)=>{

let data=snapshot.val();

let arr=[];

for(let k in data){

if(
ADMINS.includes(
k.toLowerCase()
)
){
continue;
}

arr.push({
name:k,
poin:data[k].poin||0
});

}

arr.sort((a,b)=>
b.poin-a.poin
);

let html=`

<div class="card">

<h2 style="color:#ffd700;">
🏆 LEADERBOARD
</h2>

`;

arr.forEach((u,i)=>{

html += `

<div class="shop-item">

<div>
${i+1}. ${u.name}
</div>

<div>
${u.poin}
</div>

</div>

`;

});

html += `</div>`;

document.getElementById(
"content"
).innerHTML=html;

});

};
window.addPointUser = async function () {
  let user = document.getElementById("target-user").value;
  let point = parseInt(document.getElementById("add-point").value);

  const snap = await get(ref(db, "players/" + user));
  if (!snap.exists()) return alert("User tidak ada");

  let data = snap.val();

  await update(ref(db, "players/" + user), {
    poin: (data.poin || 0) + point
  });

  alert("Point ditambahkan");
};
window.addPointUser = async function () {
  let user = document.getElementById("target-user").value;
  let point = parseInt(document.getElementById("add-point").value);

  const snap = await get(ref(db, "players/" + user));
  if (!snap.exists()) return alert("User tidak ada");

  let data = snap.val();

  await update(ref(db, "players/" + user), {
    poin: (data.poin || 0) + point
  });

  alert("Point ditambahkan");
};
window.banUser = async function () {
  let user = document.getElementById("ban-user").value;

  await update(ref(db, "players/" + user), {
    banned: true
  });

  alert("User di-ban");
};

window.unbanUser = async function () {
  let user = document.getElementById("ban-user").value;

  await update(ref(db, "players/" + user), {
    banned: false
  });

  alert("User di-unban");
};
window.loadAllPoints = function () {
  onValue(ref(db, "players"), (snap) => {
    let data = snap.val();
    let html = "";

    for (let k in data) {
      html += `
        <div class="shop-item">
          <div>${k}</div>
          <div>${data[k].poin || 0}</div>
        </div>
      `;
    }

    document.getElementById("all-user-points").innerHTML = html;
  });
};
window.deleteGameAdmin = async function () {
  let index = document.getElementById("delete-game-index").value;

  const snap = await get(ref(db, "games"));
  let data = snap.val();

  if (!data) return alert("Tidak ada game");

  let keys = Object.keys(data);
  let key = keys[index];

  if (!key) return alert("Game tidak ditemukan");

  await remove(ref(db, "games/" + key));

  alert("Game dihapus");
};
window.addPointSelf = async function () {
  let point = Number(document.getElementById("add-self-point").value);

  if (!point || point <= 0) {
    return alert("Masukkan jumlah poin valid");
  }

  const snap = await get(ref(db, "players/" + username));

  if (!snap.exists()) return;

  let data = snap.val();

  let newPoint = (data.poin || 0) + point;

  await update(ref(db, "players/" + username), {
    poin: newPoint
  });

  poin = newPoint; // update local juga

  updateUI();

  alert("Point admin berhasil ditambahkan: +" + point);
};
window.sendAnnouncement = async function () {
  let text = document.getElementById("announce-text").value;

  if (!text) return alert("Isi pengumuman dulu!");

  await set(ref(db, "announcement"), {
    text: text,
    time: Date.now(),
    from: username
  });

  alert("Pengumuman terkirim!");
};
window.showDailyLogin = function () {

let html = `<div class="card">
<h2 style="color:#ffd700;">📅 DAILY LOGIN 30 HARI</h2>
<p>Ambil reward tiap hari!</p>
<div style="display:grid;grid-template-columns:repeat(5,1fr);gap:8px;margin-top:15px;">`;

for(let i=1;i<=30;i++){
  html += `
    <button id="day-${i}" onclick="claimDay(${i})"
    style="padding:10px;border-radius:10px;border:none;background:#111;color:white;">
      Day ${i}
    </button>
  `;
}

html += `</div></div>`;

document.getElementById("content").innerHTML = html;

loadDailyStatus();
};
window.claimDay = async function(day){

const snap = await get(ref(db,"players/"+username));
if(!snap.exists()) return;

let data = snap.val();

let lastDay = data.lastDay || 0;

if(day !== lastDay + 1){
  return alert("Harus urut dari hari " + (lastDay + 1));
}

let reward = day * 10; // makin tinggi hari makin besar reward

poin += reward;

await update(ref(db,"players/"+username), {
  poin: poin,
  lastDay: day
});

updateUI();
loadDailyStatus();

alert("Day "+day+" claim +"+reward+" point");
};
function loadDailyStatus(){

get(ref(db,"players/"+username)).then((snap)=>{

if(!snap.exists()) return;

let data = snap.val();

let lastDay = data.lastDay || 0;

for(let i=1;i<=30;i++){

let btn = document.getElementById("day-"+i);

if(!btn) continue;

if(i <= lastDay){
  btn.style.background = "#00aa55";
  btn.innerText = "✔ Day " + i;
} 
else if(i === lastDay + 1){
  btn.style.background = "#ff0055";
} 
else {
  btn.style.opacity = "0.4";
  btn.disabled = true;
}

}

});
}
window.showGames = function(){

  onValue(ref(db,"announcement"), (snap) => {
    let data = snap.val();

    let announceHTML = "";

    if(data){
      announceHTML = `
        <div class="card" style="border:1px solid #ffd700;">
          <h3 style="color:#ffd700;">📢 PENGUMUMAN</h3>
          <p>${data.text}</p>
          <small style="color:#aaa;">oleh ${data.from}</small>
        </div>
      `;
    }

    onValue(ref(db,"games"), (snapshot)=>{

      let gdata = snapshot.val();
      let html = announceHTML; // penting

      for(let k in gdata){
        let g = gdata[k];

        html += `
          <div class="game">
            <img src="${g.image}">
            <h2>${g.name}</h2>
          </div>
        `;
      }

      document.getElementById("content").innerHTML = html;

    });

  });

};
window.toggleRankList = function(){
  let box = document.getElementById("rank-box");

  if(!box) return;

  if(box.style.display === "none"){
    box.style.display = "block";
  } else {
    box.style.display = "none";
  }
};
window.createGiftCode = async function () {
  let code = document.getElementById("gift-code-create").value;
  let point = parseInt(document.getElementById("gift-point-create").value);

  if (!code || !point) return alert("Isi semua!");

  await set(ref(db, "giftcodes/" + code), {
    point: point,
    used: false
  });

  alert("Gift code dibuat!");
};
window.useGiftCode = async function () {
  let code = document.getElementById("gift-code-input").value;

  const snap = await get(ref(db, "giftcodes/" + code));

  if (!snap.exists()) return alert("Code tidak valid!");

  let data = snap.val();

  if (data.used) return alert("Code sudah dipakai!");

  poin += data.point;

  await update(ref(db, "giftcodes/" + code), {
    used: true
  });

  await saveData();
  updateUI();

  alert("Berhasil claim +" + data.point + " point!");
};
window.createGiftCode = async function () {
  let code = document.getElementById("gift-code").value.trim();
  let point = parseInt(document.getElementById("gift-point").value);

  if (!code || !point) return alert("Isi semua!");

  await set(ref(db, "giftcodes/" + code), {
    point: point,
    used: false,
    createdBy: username
  });

  alert("Gift code berhasil dibuat!");
  loadGiftCodes();
};
window.redeemGiftCode = async function () {
  let code = document.getElementById("redeem-code").value.trim();

  const snap = await get(ref(db, "giftcodes/" + code));

  if (!snap.exists()) return alert("Kode tidak valid!");

  let data = snap.val();

  if (data.used) return alert("Kode sudah dipakai!");

  poin += data.point;

  await update(ref(db, "giftcodes/" + code), {
    used: true,
    usedBy: username
  });

  await saveData();
  updateUI();

  alert("Berhasil claim +" + data.point + " point!");
};
window.banUser = async function () {
  let user = document.getElementById("ban-user").value.trim();

  if (!user) return alert("Masukkan username");

  await update(ref(db, "players/" + user), {
    banned: true
  });

  alert("User berhasil diban");
};
window.unbanUser = async function () {
  let user = document.getElementById("ban-user").value.trim();

  if (!user) return alert("Masukkan username");

  await update(ref(db, "players/" + user), {
    banned: false
  });

  alert("User berhasil di-unban");
};
window.loadOnlineUsers = function () {
  onValue(ref(db, "players"), (snap) => {
    let data = snap.val();
    let html = "";

    for (let k in data) {
      let status = data[k].banned ? "🚫 BANNED" : "🟢 ONLINE";

      // admin tidak ditampilkan (opsional)
      if (k === username) continue;

      html += `
        <div class="shop-item">
          <div>${k}</div>
          <div>${status}</div>
        </div>
      `;
    }

    document.getElementById("online-list").innerHTML = html;
  });
};
window.loadAllPoints = function () {

  if (!isAdmin()) return;

  onValue(ref(db, "players"), (snap) => {
    let data = snap.val();
    let html = "";

    for (let k in data) {

      // admin bisa disembunyikan (opsional)
      if (ADMINS.includes(k)) continue;

      html += `
        <div class="shop-item">
          <div>${k}</div>
          <div>💰 ${data[k].poin || 0}</div>
        </div>
      `;
    }

    document.getElementById("all-user-points").innerHTML = html;
  });
};
window.sendAnnouncement = async function () {

  if (!ADMINS.includes(username)) {
    return alert("Bukan admin!");
  }

  let text = document.getElementById("announce-text").value;

  if (!text) return alert("Isi pengumuman dulu!");

  await set(ref(db, "announcement"), {
    text: text,
    time: Date.now(),
    from: username
  });

  alert("Pengumuman terkirim!");
};
window.deleteGameAdmin = async function () {

  if (!ADMINS.includes(username)) {
    return alert("Bukan admin!");
  }

  const snap = await get(ref(db, "games"));
  let data = snap.val();

  if (!data) return alert("Tidak ada game");

  let keys = Object.keys(data);

  let index = Number(document.getElementById("delete-game-index").value);

  if (isNaN(index) || index < 0 || index >= keys.length) {
    return alert("Index tidak valid");
  }

  let key = keys[index];

  await remove(ref(db, "games/" + key));

  alert("Game berhasil dihapus");

  showGames(); // refresh tampilan
};
</script>

</body>
</html>
