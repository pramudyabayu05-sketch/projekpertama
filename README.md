# projekpertama
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <title>Happy Valentine 💖</title>
    <style>
        body {
            background: linear-gradient(to right, #ffdde1, #ee9ca7);
            font-family: 'Segoe UI', sans-serif;
            text-align: center;
            height: 100vh;
            margin: 0;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        .card {
            background: white;
            padding: 40px;
            border-radius: 20px;
            box-shadow: 0 10px 25px rgba(0,0,0,0.2);
            max-width: 400px;
        }

        h1 {
            color: #e84393;
        }

        p {
            font-size: 18px;
            color: #444;
        }

        button {
            background: #e84393;
            border: none;
            padding: 12px 25px;
            color: white;
            border-radius: 25px;
            font-size: 16px;
            cursor: pointer;
            margin-top: 20px;
        }

        button:hover {
            background: #d63031;
        }

        #message {
            margin-top: 20px;
            font-size: 20px;
            color: #2d3436;
            display: none;
        }
    </style>
</head>
<body>

<div class="card">
    <h1>Happy Valentine 💖</h1>
    <p>Untuk kamu yang selalu bikin hari aku lebih baik 😊</p>

    <button onclick="showLove()">Klik di sini</button>

    <div id="message">
        💌<br><br>
        Aku mungkin nggak sempurna,<br>
        tapi perasaanku ke kamu tulus ❤️<br><br>
        Mau nggak jadi Valentine-ku? 😳👉👈
    </div>
</div>

<script>
    function showLove() {
        document.getElementById("message").style.display = "block";
    }
</script>

</body>
</html>
