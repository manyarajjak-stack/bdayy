# bdayy
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Happy 17th Birthday Felicia ✨</title>

    <link rel="stylesheet" href="style.css">
</head>

<body>

    <!-- Background stars -->
    <div class="stars"></div>
    <div class="stars stars2"></div>

    <!-- INTRO SCREEN -->
    <section class="hero" id="home">

        <div class="planet"></div>

        <div class="hero-content">
            <p class="small-text">A SPECIAL COSMIC TRANSMISSION</p>

            <h1>
                Happy 17th Birthday
                <span>Feliciaaa</span>
            </h1>

            <p class="subtitle">
                Somewhere between the stars, time, and infinite possibilities...
                today belongs entirely to you. ✨
            </p>

            <button onclick="startJourney()">
                Begin the Journey 🚀
            </button>
        </div>

    </section>


    <!-- BIRTHDAY MESSAGE -->
    <section class="section hidden" id="message-section">

        <div class="glass-card">

            <p class="section-label">TRANSMISSION 01</p>

            <h2>To Felicia, on her 17th orbit around the Sun 💙</h2>

            <p>
                Happiest 17th birthday, Feliciaaa! 🎂✨
            </p>

            <p>
                I hope this year brings you endless happiness, beautiful memories,
                unexpected adventures, and dreams bigger than the universe itself.
            </p>

            <p>
                May you always keep shining, growing, laughing, and becoming
                everything you wish to be.
            </p>

            <p class="highlight">
                Seventeen looks absolutely cosmic on you. 🌌
            </p>

            <button onclick="openGift()">Open Your Birthday Gift 🎁</button>

        </div>

    </section>


    <!-- GIFT SECTION -->
    <section class="section hidden" id="gift-section">

        <p class="section-label">TRANSMISSION 02</p>

        <h2>A little surprise for you...</h2>

        <div class="gift-box" onclick="revealGift()">

            <div class="gift-lid"></div>

            <div class="gift-body">
                🎁
            </div>

        </div>

        <div id="gift-message" class="gift-message hidden">

            <h2>✨ Surprise Unlocked! ✨</h2>

            <p>
                Your mission for this year:
            </p>

            <ul>
                <li>✨ Laugh louder</li>
                <li>🌊 Make unforgettable memories</li>
                <li>🚀 Chase impossible dreams</li>
                <li>💙 Stay exactly as wonderfully you are</li>
                <li>🌌 Never stop exploring your universe</li>
            </ul>

            <button onclick="showMemory()">Continue Through Time ⏳</button>

        </div>

    </section>


    <!-- MEMORY SECTION -->
    <section class="section hidden" id="memory-section">

        <p class="section-label">TRANSMISSION 03</p>

        <h2>A Memory Across Time and Space 📸</h2>

        <div class="memory-container">

            <div class="photo-frame">
                <img src="memory.jpg" alt="A birthday memory">
            </div>

            <div class="memory-text">

                <h3>Some moments become memories...</h3>

                <p>
                    ...and somehow, the best memories are the ones we never realise
                    are becoming important while we are living them.
                </p>

                <p>
                    No matter how many years, moments, or galaxies pass,
                    I hope we always have memories worth looking back on. 💙
                </p>

            </div>

        </div>

        <button onclick="showCake()">One More Stop 🎂</button>

    </section>


    <!-- CAKE SECTION -->
    <section class="section hidden" id="cake-section">

        <p class="section-label">TRANSMISSION 04</p>

        <h2>Make a Wish, Felicia ✨</h2>

        <p class="cake-text">
            Click the candles to light up your 17th birthday celebration.
        </p>

        <div class="cake">

            <div class="candles">

                <div class="candle" onclick="lightCandle(this)">
                    <div class="flame"></div>
                </div>

                <div class="candle" onclick="lightCandle(this)">
                    <div class="flame"></div>
                </div>

                <div class="candle" onclick="lightCandle(this)">
                    <div class="flame"></div>
                </div>

            </div>

            <div class="cake-top"></div>
            <div class="cake-middle"></div>
            <div class="cake-bottom"></div>

        </div>

        <h1 class="number-17">17</h1>

        <button onclick="finalSurprise()">
            Make the Final Jump 🚀
        </button>

    </section>


    <!-- FINAL SECTION -->
    <section class="section hidden" id="final-section">

        <div class="final-message">

            <p class="section-label">FINAL TRANSMISSION</p>

            <h1>Happy 17th Birthday, Feliciaaa! 💙</h1>

            <p>
                Here's to another year of adventures, chaos, laughter,
                memories, and discovering new galaxies together.
            </p>

            <p class="big-quote">
                "Love is the one thing we're capable of perceiving
                that transcends dimensions of time and space."
            </p>

            <p>
                So here's to you, Felicia — may your future be as vast
                and beautiful as the universe itself. 🌌✨
            </p>

            <h2>Keep shining, birthday girl. 🚀💙</h2>

            <button onclick="location.reload()">
                Restart the Journey 🔄
            </button>

        </div>

    </section>


    <!-- CONFETTI CONTAINER -->
    <div id="confetti-container"></div>

    <script src="script.js"></script>

</body>
</html>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html {
    scroll-behavior: smooth;
}

body {
    background: #020811;
    color: white;
    font-family: Arial, sans-serif;
    overflow-x: hidden;
}


/* STARRY BACKGROUND */

.stars,
.stars2 {
    position: fixed;
    width: 100%;
    height: 100%;
    z-index: -2;
    background-image:
        radial-gradient(white 1px, transparent 1px),
        radial-gradient(#69d2e7 1px, transparent 1px);
    background-size: 70px 70px, 130px 130px;
    opacity: 0.6;
}

.stars2 {
    opacity: 0.25;
    animation: moveStars 20s linear infinite;
}

@keyframes moveStars {
    from {
        transform: translateY(0);
    }

    to {
        transform: translateY(-100px);
    }
}


/* HERO */

.hero {
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    text-align: center;
    padding: 30px;
    position: relative;
    overflow: hidden;
}

.hero::before {
    content: "";
    position: absolute;
    width: 700px;
    height: 700px;
    background: radial-gradient(
        circle,
        rgba(0, 170, 255, 0.18),
        transparent 65%
    );
    z-index: -1;
}

.hero-content {
    max-width: 800px;
}

.small-text,
.section-label {
    color: #63d9ff;
    letter-spacing: 4px;
    font-size: 12px;
    margin-bottom: 20px;
}

.hero h1 {
    font-size: clamp(3rem, 8vw, 6rem);
    margin-bottom: 20px;
}

.hero h1 span {
    display: block;
    color: #5cdcff;
    text-shadow: 0 0 20px #008cff;
}

.subtitle {
    color: #b9dce8;
    font-size: 18px;
    line-height: 1.7;
    margin: 20px auto 35px;
    max-width: 650px;
}


/* BUTTONS */

button {
    background: transparent;
    color: #7ce8ff;
    border: 1px solid #3ccce8;
    padding: 15px 25px;
    font-size: 16px;
    border-radius: 30px;
    cursor: pointer;
    transition: 0.3s;
    box-shadow: 0 0 15px rgba(60, 204, 232, 0.2);
}

button:hover {
    background: #38bcd8;
    color: #020811;
    transform: scale(1.06);
    box-shadow: 0 0 25px #38bcd8;
}


/* SECTIONS */

.section {
    min-height: 100vh;
    padding: 100px 10%;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    text-align: center;
}

.section h2 {
    font-size: clamp(2rem, 5vw, 3.5rem);
    margin-bottom: 30px;
    color: #d7f8ff;
}

.hidden {
    display: none;
}


/* GLASS CARD */

.glass-card {
    max-width: 800px;
    padding: 50px;
    border: 1px solid rgba(105, 210, 231, 0.3);
    background: rgba(3, 20, 35, 0.7);
    backdrop-filter: blur(10px);
    border-radius: 25px;
    box-shadow: 0 0 50px rgba(0, 140, 255, 0.15);
}

.glass-card p {
    font-size: 17px;
    line-height: 1.8;
    color: #c7e7f0;
    margin-bottom: 20px;
}

.highlight {
    color: #62dfff !important;
    font-size: 22px !important;
}


/* GIFT */

.gift-box {
    width: 200px;
    height: 180px;
    position: relative;
    cursor: pointer;
    margin: 30px;
    transition: 0.4s;
}

.gift-box:hover {
    transform: scale(1.08) rotate(-2deg);
}

.gift-body {
    height: 150px;
    background: linear-gradient(135deg, #0c5470, #071d35);
    border: 2px solid #62e6ff;
    border-radius: 10px;
    font-size: 80px;
    display: flex;
    align-items: center;
    justify-content: center;
    box-shadow: 0 0 30px rgba(80, 220, 255, 0.4);
}

.gift-lid {
    position: absolute;
    width: 220px;
    height: 40px;
    background: #126b86;
    top: -20px;
    left: -10px;
    border: 2px solid #62e6ff;
    border-radius: 10px;
}

.gift-message {
    max-width: 600px;
    padding: 30px;
}

.gift-message ul {
    list-style: none;
    text-align: left;
    margin: 25px 0;
    line-height: 2;
    color: #ccecf5;
}


/* MEMORY */

.memory-container {
    max-width: 1000px;
    display: flex;
    gap: 50px;
    align-items: center;
    margin: 30px 0 50px;
}

.photo-frame {
    width: 320px;
    padding: 10px;
    border: 1px solid #56d9ff;
    border-radius: 15px;
    background: rgba(10, 70, 90, 0.3);
    box-shadow: 0 0 30px rgba(73, 206, 255, 0.25);
}

.photo-frame img {
    width: 100%;
    display: block;
    border-radius: 10px;
}

.memory-text {
    max-width: 450px;
    text-align: left;
}

.memory-text h3 {
    color: #63dcff;
    font-size: 28px;
    margin-bottom: 20px;
}

.memory-text p {
    color: #c7e4ec;
    line-height: 1.8;
    margin-bottom: 15px;
}


/* CAKE */

.cake {
    position: relative;
    width: 300px;
    margin: 50px auto;
}

.cake-top,
.cake-middle,
.cake-bottom {
    margin: auto;
    border-radius: 15px;
    border: 1px solid #65e1ff;
    box-shadow: 0 0 20px rgba(0, 180, 255, 0.3);
}

.cake-top {
    width: 180px;
    height: 50px;
    background: #105d7a;
}

.cake-middle {
    width: 230px;
    height: 60px;
    background: #0b4663;
}

.cake-bottom {
    width: 280px;
    height: 70px;
    background: #082e48;
}

.candles {
    display: flex;
    justify-content: center;
    gap: 30px;
}

.candle {
    width: 12px;
    height: 70px;
    background: #78dff2;
    position: relative;
    cursor: pointer;
}

.flame {
    width: 18px;
    height: 25px;
    background: #ffdd74;
    border-radius: 50% 50% 50% 50%;
    position: absolute;
    top: -28px;
    left: -3px;
    opacity: 0;
    transition: 0.3s;
    box-shadow: 0 0 25px #ffdd74;
}

.candle.lit .flame {
    opacity: 1;
}

.number-17 {
    font-size: 100px;
    color: #63dcff;
    text-shadow: 0 0 40px #008cff;
    margin-bottom: 30px;
}


/* FINAL */

.final-message {
    max-width: 900px;
}

.final-message h1 {
    font-size: clamp(3rem, 7vw, 5rem);
    color: #67e4ff;
    margin-bottom: 30px;
}

.final-message p {
    color: #c8e8f0;
    font-size: 18px;
    line-height: 1.8;
    margin-bottom: 25px;
}

.big-quote {
    font-size: 24px !important;
    font-style: italic;
    color: #6ce5ff !important;
    border-left: 3px solid #62dfff;
    padding-left: 20px;
}

.final-message h2 {
    color: white;
}


/* CONFETTI */

.confetti {
    position: fixed;
    top: -20px;
    width: 10px;
    height: 10px;
    background: #65e4ff;
    animation: fall 4s linear forwards;
    z-index: 100;
}

@keyframes fall {
    to {
        transform: translateY(110vh) rotate(720deg);
    }
}


/* MOBILE */

@media (max-width: 700px) {

    .section {
        padding: 80px 25px;
    }

    .glass-card {
        padding: 30px 20px;
    }

    .memory-container {
        flex-direction: column;
    }

    .memory-text {
        text-align: center;
    }

    .photo-frame {
        width: 90%;
        max-width: 350px;
    }

}
function showSection(sectionId) {

    const section = document.getElementById(sectionId);

    section.classList.remove("hidden");

    setTimeout(() => {
        section.scrollIntoView({
            behavior: "smooth"
        });
    }, 100);
}


function startJourney() {

    showSection("message-section");

    createConfetti(50);
}


function openGift() {

    showSection("gift-section");
}


function revealGift() {

    const message = document.getElementById("gift-message");

    message.classList.remove("hidden");

    createConfetti(80);
}


function showMemory() {

    showSection("memory-section");
}


function showCake() {

    showSection("cake-section");
}


function lightCandle(candle) {

    candle.classList.toggle("lit");

    const allCandles =
        document.querySelectorAll(".candle");

    const litCandles =
        document.querySelectorAll(".candle.lit");

    if (litCandles.length === allCandles.length) {

        setTimeout(() => {
            createConfetti(100);
        }, 300);

    }
}


function finalSurprise() {

    showSection("final-section");

    createConfetti(150);
}


function createConfetti(amount) {

    const container =
        document.getElementById("confetti-container");

    for (let i = 0; i < amount; i++) {

        const confetti =
            document.createElement("div");

        confetti.classList.add("confetti");

        confetti.style.left =
            Math.random() * 100 + "vw";

        confetti.style.animationDelay =
            Math.random() * 2 + "s";

        confetti.style.transform =
            `rotate(${Math.random() * 360}deg)`;

        container.appendChild(confetti);

        setTimeout(() => {
            confetti.remove();
        }, 5000);
    }
}