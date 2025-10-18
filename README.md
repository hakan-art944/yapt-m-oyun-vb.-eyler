<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <title>Sayı Tahmin Oyunu</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            text-align: center;
            margin-top: 50px;
            background: #f8f9fa;
        }
        .container {
            background: #fff;
            padding: 32px;
            border-radius: 10px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.08);
            display: inline-block;
        }
        input, button {
            padding: 10px;
            font-size: 16px;
            margin: 10px;
        }
        #result {
            font-weight: bold;
            margin-top: 15px;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>Sayı Tahmin Oyunu</h1>
        <p>1 ile 1000 arasında bir sayı tuttum. Tahmin etmeye çalış!</p>
        <input type="number" id="guess" min="1" max="1000" placeholder="Tahmininizi girin">
        <button onclick="checkGuess()">Tahmin Et</button>
        <div id="result"></div>
        <div id="attempts"></div>
        <button onclick="restartGame()" style="display:none" id="restartBtn">Tekrar Oyna</button>
    </div>

    <script>
        let randomNumber = Math.floor(Math.random() * 1000) + 1;
        let attempts = 0;
        document.getElementById("attempts").innerText = "Deneme: 0";

        function checkGuess() {
            const guessInput = document.getElementById("guess");
            let guess = parseInt(guessInput.value);
            if (isNaN(guess) || guess < 1 || guess > 1000) {
                document.getElementById("result").innerText = "Geçerli bir sayı girin (1-1000)!";
                return;
            }
            attempts++;
            document.getElementById("attempts").innerText = "Deneme: " + attempts;

            if (guess < randomNumber) {
                document.getElementById("result").innerText = "Daha büyük bir sayı girin.";
            } else if (guess > randomNumber) {
                document.getElementById("result").innerText = "Daha küçük bir sayı girin.";
            } else {
                document.getElementById("result").innerText = `Tebrikler! ${attempts} denemede buldunuz! Sayı: ${randomNumber}`;
                document.getElementById("restartBtn").style.display = "inline-block";
            }
            guessInput.value = '';
            guessInput.focus();
        }

        function restartGame() {
            randomNumber = Math.floor(Math.random() * 1000) + 1;
            attempts = 0;
            document.getElementById("result").innerText = "";
            document.getElementById("attempts").innerText = "Deneme: 0";
            document.getElementById("restartBtn").style.display = "none";
            document.getElementById("guess").value = '';
            document.getElementById("guess").focus();
        }
    </script>
</body>
</html>
yaptığım oyunlaaaaaaaar ve benzeri
