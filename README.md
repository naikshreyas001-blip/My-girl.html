<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Be My Girl? 💗</title>
    <link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Press+Start+2P&family=Fredoka:wght@600&display=swap">
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            background-color: #0d0d0d;
            color: #ff85a2;
            font-family: 'Fredoka', cursive, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            text-align: center;
            padding: 20px;
        }

        .container {
            background-color: #1a1a1a;
            border: 3px solid #ff2a70;
            padding: 40px 30px;
            border-radius: 20px;
            box-shadow: 0 0 20px rgba(255, 42, 112, 0.4);
            max-width: 400px;
            width: 100%;
        }

        h1 {
            color: #ff85a2;
            font-size: 2rem;
            margin-bottom: 30px;
            text-shadow: 0 0 10px rgba(255, 133, 162, 0.5);
        }

        .btn-group {
            display: flex;
            justify-content: center;
            gap: 20px;
            flex-wrap: wrap;
        }

        button {
            font-size: 1.2rem;
            padding: 12px 24px;
            border: none;
            border-radius: 50px;
            cursor: pointer;
            font-family: inherit;
            transition: transform 0.2s, background-color 0.3s, color 0.3s;
        }

        button:active {
            transform: scale(0.95);
        }

        .btn-yes {
            background-color: #ff2a70;
            color: #ffffff;
            box-shadow: 0 0 15px rgba(255, 42, 112, 0.6);
        }

        .btn-yes:hover {
            background-color: #ff548e;
        }

        .btn-no {
            background-color: #ff85a2;
            color: #0d0d0d;
        }

        .btn-no.warning {
            background-color: #ff0033 !important;
            color: #ffffff !important;
            box-shadow: 0 0 15px rgba(255, 0, 51, 0.8);
        }

        /* Second screen (Yes screen) */
        .love-screen {
            display: none;
        }

        .love-screen h1 {
            font-family: 'Press Start 2P', monospace;
            color: #ff2a70;
            font-size: 1.5rem;
            line-height: 1.8;
            text-shadow: 3px 3px 0px #ff85a2;
            word-wrap: break-word;
            margin-bottom: 20px;
        }

        /* Credit tag styling */
        .credit {
            font-family: 'Press Start 2P', monospace;
            font-size: 0.75rem;
            color: #ff85a2;
            opacity: 0.8;
            margin-top: 15px;
            letter-spacing: 1px;
        }
    </style>
</head>
<body>

    <!-- Question Screen -->
    <div class="container" id="questionCard">
        <h1>Do u would be my girl?</h1>
        <div class="btn-group">
            <button class="btn-yes" onclick="handleYes()">yes 💗</button>
            <button class="btn-no" id="noBtn" onclick="handleNo()">no 😡</button>
        </div>
    </div>

    <!-- Success Screen -->
    <div class="container love-screen" id="loveCard">
        <h1>Yes I love youu too 💗💗</h1>
        <p class="credit">@iamshreyasnaik</p>
    </div>

    <script>
        let noClickCount = 0;

        function handleNo() {
            const noBtn = document.getElementById('noBtn');
            noClickCount++;

            if (noClickCount === 1) {
                noBtn.classList.add('warning');
                alert("you can't say no to him if you will tap again on me u will not be safe.");
            } else if (noClickCount >= 2) {
                alert("no option you can only answer yes💗");
                noBtn.style.display = 'none';
            }
        }

        function handleYes() {
            document.getElementById('questionCard').style.display = 'none';
            document.getElementById('loveCard').style.display = 'block';
        }
    </script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Be My Girl? 💗</title>
    <link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Press+Start+2P&family=Fredoka:wght@600&display=swap">
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            background-color: #0d0d0d;
            color: #ff85a2;
            font-family: 'Fredoka', cursive, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            text-align: center;
            padding: 20px;
        }

        .container {
            background-color: #1a1a1a;
            border: 3px solid #ff2a70;
            padding: 40px 30px;
            border-radius: 20px;
            box-shadow: 0 0 20px rgba(255, 42, 112, 0.4);
            max-width: 400px;
            width: 100%;
        }

        h1 {
            color: #ff85a2;
            font-size: 2rem;
            margin-bottom: 30px;
            text-shadow: 0 0 10px rgba(255, 133, 162, 0.5);
        }

        .btn-group {
            display: flex;
            justify-content: center;
            gap: 20px;
            flex-wrap: wrap;
        }

        button {
            font-size: 1.2rem;
            padding: 12px 24px;
            border: none;
            border-radius: 50px;
            cursor: pointer;
            font-family: inherit;
            transition: transform 0.2s, background-color 0.3s, color 0.3s;
        }

        button:active {
            transform: scale(0.95);
        }

        .btn-yes {
            background-color: #ff2a70;
            color: #ffffff;
            box-shadow: 0 0 15px rgba(255, 42, 112, 0.6);
        }

        .btn-yes:hover {
            background-color: #ff548e;
        }

        .btn-no {
            background-color: #ff85a2;
            color: #0d0d0d;
        }

        .btn-no.warning {
            background-color: #ff0033 !important;
            color: #ffffff !important;
            box-shadow: 0 0 15px rgba(255, 0, 51, 0.8);
        }

        /* Second screen (Yes screen) */
        .love-screen {
            display: none;
        }

        .love-screen h1 {
            font-family: 'Press Start 2P', monospace;
            color: #ff2a70;
            font-size: 1.5rem;
            line-height: 1.8;
            text-shadow: 3px 3px 0px #ff85a2;
            word-wrap: break-word;
            margin-bottom: 20px;
        }

        /* Credit tag styling */
        .credit {
            font-family: 'Press Start 2P', monospace;
            font-size: 0.75rem;
            color: #ff85a2;
            opacity: 0.8;
            margin-top: 15px;
            letter-spacing: 1px;
        }
    </style>
</head>
<body>

    <!-- Question Screen -->
    <div class="container" id="questionCard">
        <h1>Do u would be my girl?</h1>
        <div class="btn-group">
            <button class="btn-yes" onclick="handleYes()">yes 💗</button>
            <button class="btn-no" id="noBtn" onclick="handleNo()">no 😡</button>
        </div>
    </div>

    <!-- Success Screen -->
    <div class="container love-screen" id="loveCard">
        <h1>Yes I love youu too 💗💗</h1>
        <p class="credit">@iamshreyasnaik</p>
    </div>

    <script>
        let noClickCount = 0;

        function handleNo() {
            const noBtn = document.getElementById('noBtn');
            noClickCount++;

            if (noClickCount === 1) {
                noBtn.classList.add('warning');
                alert("you can't say no to him if you will tap again on me u will not be safe.");
            } else if (noClickCount >= 2) {
                alert("no option you can only answer yes💗");
                noBtn.style.display = 'none';
            }
        }

        function handleYes() {
            document.getElementById('questionCard').style.display = 'none';
            document.getElementById('loveCard').style.display = 'block';
        }
    </script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Be My Girl? 💗</title>
    <link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Press+Start+2P&family=Fredoka:wght@600&display=swap">
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            background-color: #0d0d0d;
            color: #ff85a2;
            font-family: 'Fredoka', cursive, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            text-align: center;
            padding: 20px;
        }

        .container {
            background-color: #1a1a1a;
            border: 3px solid #ff2a70;
            padding: 40px 30px;
            border-radius: 20px;
            box-shadow: 0 0 20px rgba(255, 42, 112, 0.4);
            max-width: 400px;
            width: 100%;
        }

        h1 {
            color: #ff85a2;
            font-size: 2rem;
            margin-bottom: 30px;
            text-shadow: 0 0 10px rgba(255, 133, 162, 0.5);
        }

        .btn-group {
            display: flex;
            justify-content: center;
            gap: 20px;
            flex-wrap: wrap;
        }

        button {
            font-size: 1.2rem;
            padding: 12px 24px;
            border: none;
            border-radius: 50px;
            cursor: pointer;
            font-family: inherit;
            transition: transform 0.2s, background-color 0.3s, color 0.3s;
        }

        button:active {
            transform: scale(0.95);
        }

        .btn-yes {
            background-color: #ff2a70;
            color: #ffffff;
            box-shadow: 0 0 15px rgba(255, 42, 112, 0.6);
        }

        .btn-yes:hover {
            background-color: #ff548e;
        }

        .btn-no {
            background-color: #ff85a2;
            color: #0d0d0d;
        }

        .btn-no.warning {
            background-color: #ff0033 !important;
            color: #ffffff !important;
            box-shadow: 0 0 15px rgba(255, 0, 51, 0.8);
        }

        /* Second screen (Yes screen) */
        .love-screen {
            display: none;
        }

        .love-screen h1 {
            font-family: 'Press Start 2P', monospace;
            color: #ff2a70;
            font-size: 1.5rem;
            line-height: 1.8;
            text-shadow: 3px 3px 0px #ff85a2;
            word-wrap: break-word;
            margin-bottom: 20px;
        }

        /* Credit tag styling */
        .credit {
            font-family: 'Press Start 2P', monospace;
            font-size: 0.75rem;
            color: #ff85a2;
            opacity: 0.8;
            margin-top: 15px;
            letter-spacing: 1px;
        }
    </style>
</head>
<body>

    <!-- Question Screen -->
    <div class="container" id="questionCard">
        <h1>Do u would be my girl?</h1>
        <div class="btn-group">
            <button class="btn-yes" onclick="handleYes()">yes 💗</button>
            <button class="btn-no" id="noBtn" onclick="handleNo()">no 😡</button>
        </div>
    </div>

    <!-- Success Screen -->
    <div class="container love-screen" id="loveCard">
        <h1>Yes I love youu too 💗💗</h1>
        <p class="credit">@iamshreyasnaik</p>
    </div>

    <script>
        let noClickCount = 0;

        function handleNo() {
            const noBtn = document.getElementById('noBtn');
            noClickCount++;

            if (noClickCount === 1) {
                noBtn.classList.add('warning');
                alert("you can't say no to him if you will tap again on me u will not be safe.");
            } else if (noClickCount >= 2) {
                alert("no option you can only answer yes💗");
                noBtn.style.display = 'none';
            }
        }

        function handleYes() {
            document.getElementById('questionCard').style.display = 'none';
            document.getElementById('loveCard').style.display = 'block';
        }
    </script>
</body>
</html>
