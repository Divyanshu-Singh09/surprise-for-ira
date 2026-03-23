<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>For IRA 💖</title>
    <style>
        body {
            margin: 0;
            padding: 0;
            height: 100vh;
            /* Gentle pastel pink to soft peach background */
            background: linear-gradient(135deg, #ffe6f2, #ffe6e6);
            font-family: 'Comic Sans MS', 'Arial Rounded MT Bold', sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            text-align: center;
            overflow: hidden;
            cursor: pointer;
            user-select: none;
            transition: background 1s ease;
        }

        .content {
            z-index: 10;
        }

        h1 {
            color: #ff66b3;
            font-size: 3.5rem;
            margin: 15px 0;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.1);
        }

        /* Floating animation for the cute emojis */
        .emojis {
            font-size: 3rem;
            animation: float 3s ease-in-out infinite;
        }

        @keyframes float {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-15px); }
        }

        /* Styling for the hidden diamond message */
        #heera-message {
            display: none;
            color: #0099cc;
            font-size: 4.5rem;
            font-weight: bold;
            text-shadow: 0 0 15px rgba(0, 204, 255, 0.4);
            /* Bouncy pop-in animation */
            animation: popIn 0.8s cubic-bezier(0.68, -0.55, 0.265, 1.55) forwards;
        }

        @keyframes popIn {
            0% { transform: scale(0); opacity: 0; }
            100% { transform: scale(1); opacity: 1; }
        }

        /* Falling Diamonds */
        .diamond {
            position: fixed;
            top: -50px;
            z-index: 1;
            pointer-events: none;
            animation: fall linear forwards;
        }

        @keyframes fall {
            to { transform: translateY(110vh) rotate(360deg); }
        }
    </style>
</head>
<body>

    <div id="step-1" class="content">
        <div class="emojis">😻 😽 🥺 ✨ 🎀</div>
        <h1>Hello IRA , Never be sad</h1>
        <div class="emojis">💖 🥰 😸 🌸 🐾</div>
    </div>

    <div id="step-2" class="content">
        <div id="heera-message">Because aap hain ek Heera 💎</div>
    </div>

    <script>
        let isClicked = false;

        document.body.addEventListener('click', function() {
            // Prevent multiple clicks restarting the animation
            if (isClicked) return; 
            isClicked = true;
            
            // Hide the first message
            document.getElementById('step-1').style.display = 'none';
            
            // Show the "Heera" message
            document.getElementById('heera-message').style.display = 'block';
            
            // Change background to a sparkly ice-blue/diamond color
            document.body.style.background = 'linear-gradient(135deg, #e0f7fa, #b2ebf2)';
            
            // Start raining diamonds every 100 milliseconds
            setInterval(createDiamond, 100);
        });

        function createDiamond() {
            const diamond = document.createElement('div');
            diamond.classList.add('diamond');
            diamond.innerText = '💎';
            
            // Randomize where the diamond drops from (horizontal position)
            diamond.style.left = Math.random() * 100 + 'vw';
            
            // Randomize diamond size
            diamond.style.fontSize = (Math.random() * 20 + 15) + 'px'; 
            
            // Randomize how fast it falls (between 2 and 5 seconds)
            const duration = Math.random() * 3 + 2;
            diamond.style.animationDuration = duration + 's';
            
            document.body.appendChild(diamond);
            
            // Clean up: remove diamond from memory after it falls past the screen
            setTimeout(() => {
                diamond.remove();
            }, duration * 1000);
        }
    </script>
</body>
</html>
