<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Pwede mo ba akong ilibre?</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <div class="container">
        <h1>Pwede mo ba akong ilibre? 🥺</h1>
        <div class="panda-container">
            <img id="panda-img" src="../assets/panda_ask.png" alt="Cute Panda Asking" onerror="this.src='https://placehold.co/200x200?text=Panda+Asking'">
        </div>
        <div class="buttons">
            <button id="yes-btn" class="btn">Yes</button>
            <button id="no-btn" class="btn">No</button>
        </div>
    </div>
    <div id="toast" class="toast">Please? 🥺</div>
    <audio id="bgm" loop>
        <source src="music/bgm.mp3" type="audio/mpeg">
        Your browser does not support the audio element.
    </audio>
    <script src="script.js"></script>
</body>
</html>
