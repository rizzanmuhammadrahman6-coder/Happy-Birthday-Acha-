<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Happy Birthday 🎂</title>

<style>
body{
    margin:0;
    font-family:'Segoe UI',sans-serif;
    overflow:hidden;
    background:linear-gradient(180deg,#ff9ecf,#ffd6ec);
    color:white;
}

/* center */
.center{
    position:absolute;
    top:50%;
    left:50%;
    transform:translate(-50%,-50%);
}

/* password */
#lock{text-align:center}
input{
    padding:12px;
    border:none;
    border-radius:12px;
    text-align:center;
}

/* amplop */
#gift{
    font-size:70px;
    display:none;
    cursor:pointer;
}

/* text */
#text{
    position:absolute;
    top:50%;
    left:50%;
    transform:translate(-50%,-50%);
    width:85%;
    max-width:400px;
    text-align:center;
    font-size:18px;
    opacity:0;
}

/* animasi */
.show{animation:fadeIn 1s forwards}
.hide{animation:fadeOut 1s forwards}

@keyframes fadeIn{
    from{opacity:0; transform:translate(-50%,-40%)}
    to{opacity:1; transform:translate(-50%,-50%)}
}
@keyframes fadeOut{
    to{opacity:0; transform:translate(-50%,-60%)}
}

/* balon */
.balloon{
    position:absolute;
    font-size:24px;
    animation:floatUp linear infinite;
    cursor:pointer;
}

@keyframes floatUp{
    100%{transform:translateY(-110vh)}
}

/* confetti */
.confetti{
    position:absolute;
    width:6px;
    height:6px;
    background:white;
    animation:fall linear infinite;
}

@keyframes fall{
    100%{transform:translateY(110vh)}
}

/* progress */
#progress{
    position:absolute;
    bottom:20px;
    left:50%;
    transform:translateX(-50%);
    width:70%;
    height:8px;
    background:rgba(255,255,255,0.3);
    border-radius:10px;
    overflow:hidden;
}
#bar{
    width:0%;
    height:100%;
    background:white;
}

/* ending */
#final{
    position:absolute;
    top:50%;
    left:50%;
    transform:translate(-50%,-50%) scale(0);
    text-align:center;
    font-size:26px;
    transition:1s;
}
</style>
</head>

<body>

<!-- PASSWORD -->
<div id="lock" class="center">
    <h3>Masukkan kode 🎂</h3>
    <input type="password" id="pass">
</div>

<!-- AMPOP -->
<div id="gift" class="center">🎁</div>

<!-- TEXT -->
<div id="text"></div>

<!-- PROGRESS -->
<div id="progress"><div id="bar"></div></div>

<!-- ENDING -->
<div id="final">
🎉 HAPPY BIRTHDAY 🎂<br>
Raisya Arsyifa Rahman 💖<br><br>
Semoga selalu bahagia ✨
</div>

<!-- AUDIO -->
<audio id="audio" loop>
<source src="https://cdn.pixabay.com/download/audio/2022/10/25/audio_946f2e6c66.mp3">
</audio>

<script>

let pass=document.getElementById("pass");
let lock=document.getElementById("lock");
let gift=document.getElementById("gift");
let audio=document.getElementById("audio");

audio.volume=0.3;

// password
pass.addEventListener("keyup",()=>{
    if(pass.value==="200413"){
        lock.style.display="none";
        gift.style.display="block";
        audio.play().catch(()=>{});
    }
});

// buka hadiah
gift.onclick=()=>{
    gift.style.transform="translate(-50%,-50%) scale(0)";
    setTimeout(()=>{
        gift.style.display="none";
        mulai();
    },400);
};

// teks
let teks=[
"hari ini hari spesial banget 🎂",
"karena adiku Raisya Arsyifa Rahman ulang tahun 💖",
"",
"selamat ulang tahun ya aca 🎉",
"semoga panjang umur dan sehat selalu",
"semoga semua yang aca inginkan tercapai",
"",
"maafin kaka ya belum kasih kado buat aca 😔",
"maafin kaka juga ngucapinnya telat",
"",
"tapi doa terbaik selalu ada buat aca 💖",
"",
"jadi anak yang sholeh ya",
"jangan lupain mama ayah kaka abang",
"kita semua sayang banget sama aca",
"",
"jangan nakal ya, nurut sama orang tua",
"kita akan selalu memberikan yang terbaik untuk kamu",
"",
"fokus kerjain tugas-tugasnya ya",
"jangan lupain sholat dimanapun",
"",
"kalau kumon jangan ngambek lagi ya 😄",
"aca kan udah gede hehe",
"",
"terima kasih sudah jadi adik yang baik 💕"
];

let i=0;
let text=document.getElementById("text");

function mulai(){
    tampil();
    balon();
    confetti();
}

function tampil(){
    if(i<teks.length){
        text.innerHTML=teks[i];
        text.className="show";

        setTimeout(()=>{
            text.className="hide";
            i++;
            setTimeout(tampil,1200);
        },3500);
    }
}

// balon klik
let count=0;
let bar=document.getElementById("bar");

function balon(){
    setInterval(()=>{
        let b=document.createElement("div");
        b.className="balloon";
        b.innerHTML="🎈";
        b.style.left=Math.random()*100+"vw";
        b.style.animationDuration=(4+Math.random()*2)+"s";

        b.onclick=()=>{
            count++;
            bar.style.width=(count*10)+"%";
            b.innerHTML="💖";

            if(count>=10){
                ending();
            }
        };

        document.body.appendChild(b);
        setTimeout(()=>b.remove(),6000);
    },400);
}

// confetti
function confetti(){
    setInterval(()=>{
        let c=document.createElement("div");
        c.className="confetti";
        c.style.left=Math.random()*100+"vw";
        c.style.animationDuration=(3+Math.random()*2)+"s";
        document.body.appendChild(c);
        setTimeout(()=>c.remove(),5000);
    },200);
}

function ending(){
    document.getElementById("final").style.transform="translate(-50%,-50%) scale(1.2)";
}

</script>

</body>
</html>
