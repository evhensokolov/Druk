# Druk
<!DOCTYPE html>
<html lang="uk">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Тренажер клавіатури та миші</title>

<style>
    body{
        font-family: Arial, sans-serif;
        background: linear-gradient(to right, #74ebd5, #ACB6E5);
        text-align: center;
        margin:0;
        padding:0;
    }

    h1{
        color:#fff;
        margin-top:20px;
    }

    .container{
        background:white;
        width:80%;
        margin:20px auto;
        padding:20px;
        border-radius:20px;
        box-shadow:0 0 15px rgba(0,0,0,0.2);
    }

    button{
        padding:12px 25px;
        margin:10px;
        font-size:18px;
        border:none;
        border-radius:10px;
        cursor:pointer;
        background:#4CAF50;
        color:white;
        transition:0.3s;
    }

    button:hover{
        background:#45a049;
        transform:scale(1.05);
    }

    #letter{
        font-size:100px;
        color:#ff5722;
        margin:20px;
        font-weight:bold;
    }

    #result{
        font-size:24px;
        margin-top:15px;
        color:#333;
    }

    #mouse-area{
        width:500px;
        height:300px;
        background:#f0f0f0;
        margin:20px auto;
        border:3px dashed #555;
        position:relative;
        overflow:hidden;
        border-radius:20px;
    }

    #target{
        width:60px;
        height:60px;
        background:red;
        border-radius:50%;
        position:absolute;
        cursor:pointer;
    }

    .score{
        font-size:28px;
        color:#222;
    }

    .level-title{
        color:#0066cc;
    }
</style>
</head>

<body>

<h1>🎮 Тренажер клавіатури та миші 🎮</h1>

<div class="container">

    <h2>Оберіть рівень</h2>

    <button onclick="startKeyboardLevel(1)">⌨ Рівень 1 — Літери</button>
    <button onclick="startKeyboardLevel(2)">⌨ Рівень 2 — Слова</button>
    <button onclick="startMouseLevel()">🖱 Рівень 3 — Мишка</button>

    <div id="game-area"></div>

</div>

<script>

let currentLetter = "";
let score = 0;

function startKeyboardLevel(level){

    score = 0;

    if(level === 1){

        document.getElementById("game-area").innerHTML = `
            <h2 class="level-title">Рівень 1: Натисни правильну літеру</h2>
            <div id="letter"></div>
            <div class="score">Бали: <span id="score">0</span></div>
            <div id="result"></div>
        `;

        generateLetter();

        document.onkeydown = function(event){

            if(event.key.toLowerCase() === currentLetter.toLowerCase()){
                score++;
                document.getElementById("result").innerHTML = "✅ Молодець!";
            }else{
                document.getElementById("result").innerHTML = "❌ Спробуй ще!";
            }

            document.getElementById("score").innerHTML = score;

            generateLetter();
        };
    }

    if(level === 2){

        let words = ["кіт", "сонце", "школа", "друг", "яблуко"];
        let randomWord = words[Math.floor(Math.random()*words.length)];

        document.getElementById("game-area").innerHTML = `
            <h2 class="level-title">Рівень 2: Надрукуй слово</h2>
            <h1>${randomWord}</h1>
            <input type="text" id="wordInput" placeholder="Введи слово">
            <br>
            <button onclick="checkWord('${randomWord}')">Перевірити</button>
            <div id="result"></div>
        `;
    }
}

function generateLetter(){

    let letters = "АБВГДЕЄЖЗИІЇЙКЛМНОПРСТУФХЦЧШЩЮЯ";
    currentLetter = letters[Math.floor(Math.random()*letters.length)];

    document.getElementById("letter").innerHTML = currentLetter;
}

function checkWord(word){

    let input = document.getElementById("wordInput").value;

    if(input.toLowerCase() === word.toLowerCase()){
        document.getElementById("result").innerHTML = "🎉 Правильно!";
    }else{
        document.getElementById("result").innerHTML = "❌ Неправильно!";
    }
}

function startMouseLevel(){

    score = 0;

    document.getElementById("game-area").innerHTML = `
        <h2 class="level-title">Рівень 3: Лови кружечок мишкою</h2>
        <div class="score">Бали: <span id="mouseScore">0</span></div>
        <div id="mouse-area">
            <div id="target"></div>
        </div>
    `;

    let target = document.getElementById("target");
    let area = document.getElementById("mouse-area");

    moveTarget();

    target.onclick = function(){

        score++;
        document.getElementById("mouseScore").innerHTML = score;

        moveTarget();
    };

    function moveTarget(){

        let x = Math.random() * 430;
        let y = Math.random() * 230;

        target.style.left = x + "px";
        target.style.top = y + "px";
    }
}

</script>

</body>
</html>
