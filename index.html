<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<meta name="viewport"
content="width=device-width, initial-scale=1,
maximum-scale=1,user-scalable=no">

<title>CABAL Mobile RPG</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    touch-action: none;
}

body {
    overflow: hidden;
    background: #080d18;
    font-family: Arial, sans-serif;
}

canvas {
    display: block;
}

#ui {
    position: fixed;
    inset: 0;
    pointer-events: none;
}

#status {
    position: absolute;
    top: 15px;
    left: 12px;
    width: 190px;
    background: #101b2ddd;
    padding: 10px;
    border-radius: 10px;
    color: white;
    font-size: 12px;
}

.bar {
    height: 9px;
    background: #333;
    margin: 5px 0;
    border-radius: 5px;
    overflow: hidden;
}

#hp {background: #ed334f; width:100%;height:100%}
#mp {background: #258cff; width:100%;height:100%}
#sp {background: #ffd33d; width:0%;height:100%}

#joystick {
    pointer-events: auto;
    position: absolute;
    bottom: 35px;
    left: 25px;
    width: 125px;
    height: 125px;
    border-radius: 50%;
    background: #ffffff22;
    border: 2px solid #ffffff77;
}

#stick {
    position: absolute;
    width: 52px;
    height: 52px;
    left: 34px;
    top: 34px;
    border-radius: 50%;
    background: #bdeaffaa;
    border: 2px solid white;
}

#skills {
    pointer-events: auto;
    position: absolute;
    bottom: 25px;
    right: 15px;
    display: grid;
    grid-template-columns: repeat(2,65px);
    gap: 10px;
}

.skill {
    width: 65px;
    height: 65px;
    border-radius: 15px;
    background: linear-gradient(#28547c,#101a2d);
    color: white;
    border: 2px solid #9bcfff;
    font-size: 20px;
    font-weight: bold;
}

#actions {
    pointer-events: auto;
    position: absolute;
    bottom: 175px;
    right: 20px;
}

.action {
    display: block;
    padding: 10px;
    margin: 8px;
    border-radius: 10px;
    background: #1b3552;
    border: 1px solid gold;
    color: white;
    font-weight: bold;
}

#combo {
    display: none;
    position: absolute;
    top: 45%;
    left: 15%;
    width: 70%;
    height: 20px;
    background: #333;
    border: 2px solid white;
}

#green {
    position: absolute;
    left: 42%;
    width: 16%;
    height: 100%;
    background: #00ff62;
}

#needle {
    position: absolute;
    width: 5px;
    height: 100%;
    background: white;
}
</style>
</head>

<body>

<div id="ui">

<div id="status">
    <b>WARRIOR</b>
    <span> Lv.<span id="level">1</span></span>

    <p>HP</p>
    <div class="bar"><div id="hp"></div></div>

    <p>MP</p>
    <div class="bar"><div id="mp"></div></div>

    <p>SP</p>
    <div class="bar"><div id="sp"></div></div>

    <p>Alz: <span id="alz">0</span></p>
    <p>EXP: <span id="exp">0</span></p>
</div>

<div id="joystick">
    <div id="stick"></div>
</div>

<div id="actions">
    <button class="action" id="comboBtn">
        COMBO MODE
    </button>

    <button class="action" id="battleBtn">
        BATTLE MODE
    </button>
</div>

<div id="skills">
    <button class="skill" onclick="attack(0)">1</button>
    <button class="skill" onclick="attack(1)">2</button>
    <button class="skill" onclick="attack(2)">3</button>
    <button class="skill" onclick="attack(3)">4</button>
</div>

<div id="combo">
    <div id="green"></div>
    <div id="needle"></div>
</div>

</div>

<script src="https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.min.js"></script>

<script>

// GAME ENGINE

const scene = new THREE.Scene();

scene.background = new THREE.Color(0x7899aa);

const camera = new THREE.PerspectiveCamera(
    60,
    innerWidth / innerHeight,
    0.1,
    1000
);

const renderer = new THREE.WebGLRenderer({
    antialias: true
});

renderer.setPixelRatio(Math.min(devicePixelRatio, 1.5));
renderer.setSize(innerWidth, innerHeight);

document.body.appendChild(renderer.domElement);

// LIGHT

scene.add(new THREE.HemisphereLight(
    0xffffff,
    0x444455,
    2
));

const light = new THREE.DirectionalLight(
    0xffffff, 2
);

light.position.set(10,20,10);
scene.add(light);

// WORLD

const ground = new THREE.Mesh(
    new THREE.PlaneGeometry(150,150),
    new THREE.MeshStandardMaterial({
        color: 0x426b48
    })
);

ground.rotation.x = -Math.PI/2;
scene.add(ground);

// PLAYER

const player = new THREE.Group();

const body = new THREE.Mesh(
    new THREE.CapsuleGeometry(.4,.8,4,8),
    new THREE.MeshStandardMaterial({
        color: 0x1765a0
    })
);

body.position.y = 1;
player.add(body);

const head = new THREE.Mesh(
    new THREE.SphereGeometry(.3,16,16),
    new THREE.MeshStandardMaterial({
        color: 0xe5bd94
    })
);

head.position.y = 1.7;
player.add(head);

scene.add(player);

// CAMERA

camera.position.set(0,7,10);
camera.lookAt(0,1,0);

// GAME DATA

let level = 1;
let exp = 0;
let alz = 0;
let hp = 100;
let mp = 60;
let sp = 0;

let monsters = [];
let comboMode = false;
let comboCount = 0;
let battleMode = false;

// MONSTER

function spawnMonster() {

    const monster = new THREE.Mesh(
        new THREE.SphereGeometry(.7,16,16),
        new THREE.MeshStandardMaterial({
            color: 0x992f30
        })
    );

    monster.position.set(
        Math.random()*20-10,
        .7,
        Math.random()*20-10
    );

    scene.add(monster);

    monsters.push({
        object: monster,
        hp: 50
    });
}

for(let i=0;i<8;i++) {
    spawnMonster();
}

// ATTACK

function attack(skill) {

    if(mp < 5) return;

    mp -= 5;

    if(monsters.length === 0) return;

    const monster = monsters[0];

    let damage = 15 + skill*8;

    if(battleMode) damage *= 2;

    if(comboMode) {
        comboCount++;
        damage *= 1 + comboCount*.25;
    }

    monster.hp -= damage;

    sp = Math.min(100,sp+15);

    if(monster.hp <= 0) {

        scene.remove(monster.object);

        monsters.shift();

        exp += 25;
        alz += 10;

        if(exp >= level*100) {
            exp = 0;
            level++;
            hp = 100;
            mp = 60;
        }

        spawnMonster();
    }

    updateUI();
}

// COMBO MODE

document.getElementById("comboBtn").onclick = function() {

    comboMode = !comboMode;

    document.getElementById("combo").style.display =
        comboMode ? "block" : "none";

    comboCount = 0;
};

// BATTLE MODE

document.getElementById("battleBtn").onclick = function() {

    if(sp >= 100) {

        battleMode = true;
        sp = 0;

        player.traverse(obj => {
            if(obj.material) {
                obj.material.emissive =
                    new THREE.Color(0x0044ff);
            }
        });

        setTimeout(() => {
            battleMode = false;
            player.traverse(obj => {
                if(obj.material) {
                    obj.material.emissive =
                        new THREE.Color(0x000000);
                }
            });
        },15000);
    }

    updateUI();
};

// UI

function updateUI() {

    document.getElementById("level").textContent = level;
    document.getElementById("alz").textContent = alz;
    document.getElementById("exp").textContent = exp;

    document.getElementById("hp").style.width = hp+"%";
    document.getElementById("mp").style.width = mp/60*100+"%";
    document.getElementById("sp").style.width = sp+"%";
}

// SAVE

function saveGame() {

    localStorage.setItem("CABAL_RPG_SAVE",
        JSON.stringify({
            level,exp,alz,hp,mp,sp
        })
    );
}

function loadGame() {

    const data = localStorage.getItem("CABAL_RPG_SAVE");

    if(data) {

        const s = JSON.parse(data);

        level = s.level;
        exp = s.exp;
        alz = s.alz;
        hp = s.hp;
        mp = s.mp;
        sp = s.sp;

        updateUI();
    }
}

loadGame();

// GAME LOOP

function animate() {

    requestAnimationFrame(animate);

    camera.position.x = player.position.x;
    camera.position.z = player.position.z+10;
    camera.lookAt(player.position.x,1,player.position.z);

    renderer.render(scene,camera);
}

animate();

window.addEventListener("resize",()=>{
    camera.aspect = innerWidth/innerHeight;
    camera.updateProjectionMatrix();
    renderer.setSize(innerWidth,innerHeight);
});

setInterval(saveGame,10000);

</script>
</body>
</html>
