<!DOCTYPE html>
<html>
<head>
    <title>Happy Birthday Komal ❤️</title>
    <style>
        body {
            margin: 0;
            font-family: 'Segoe UI', sans-serif;
            text-align: center;
            background: linear-gradient(135deg, #ff758c, #ff7eb3);
            color: white;
            overflow-x: hidden;
        }

        h1 {
            margin-top: 100px;
            font-size: 50px;
            animation: fadeIn 3s ease-in-out;
        }

        h2 {
            font-weight: normal;
            animation: fadeIn 5s ease-in-out;
        }

        p {
            width: 70%;
            margin: 30px auto;
            font-size: 20px;
            line-height: 1.6;
            animation: fadeIn 6s ease-in-out;
        }

        button {
            padding: 12px 25px;
            font-size: 18px;
            border-radius: 30px;
            border: none;
            background: white;
            color: #ff4b7d;
            cursor: pointer;
            transition: 0.3s;
        }

        button:hover {
            background: #ff4b7d;
            color: white;
        }

        #surprise {
            display: none;
            font-size: 24px;
            margin-top: 20px;
            animation: fadeIn 2s ease-in-out;
        }

        footer {
            margin-top: 80px;
            padding: 20px;
            font-size: 16px;
            background: rgba(0,0,0,0.2);
        }

        @keyframes fadeIn {
            from {opacity: 0;}
            to {opacity: 1;}
        }
    </style>
</head>
<body>

    <h1>Happy Birthday Komal ❤️</h1>
    <h2>2 March 2026</h2>

    <p>
        Dear Komal,<br><br>
        On this special day, I just want you to know how much you mean to me.
        You are not just my girlfriend, you are my peace, my happiness,
        and the most beautiful part of my life.<br><br>
        Thank you for staying with me, supporting me,
        and loving me the way you do.
        I promise to always stand beside you,
        today and forever.<br><br>
        — Yours, Rishab ❤️
    </p>

    <button onclick="showMessage()">Click for a Surprise 🎁</button>

    <div id="surprise">
        Komal, I love you more than words can explain.
        You are my forever. 💖
    </div>

    <footer>
        Made with love by Rishab ❤️
    </footer>

    <script>
        function showMessage() {
            document.getElementById("surprise").style.display = "block";
        }
    </script>

</body>
</html>
