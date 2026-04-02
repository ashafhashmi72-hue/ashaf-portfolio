<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ashaf Abbas - Future AI Engineer</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;700&family=Poppins:wght@300;400;600&display=swap');
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Poppins', sans-serif;
            line-height: 1.8;
            color: #333;
            overflow-x: hidden;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        /* Header */
        header {
            background: rgba(255, 255, 255, 0.98);
            backdrop-filter: blur(20px);
            box-shadow: 0 8px 32px rgba(0,0,0,0.1);
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
            transition: all 0.3s ease;
        }

        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 1rem 0;
        }

        .logo {
            font-family: 'Playfair Display', serif;
            font-size: 2rem;
            font-weight: 700;
            background: linear-gradient(45deg, #667eea, #764ba2);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .nav-links {
            display: flex;
            list-style: none;
            gap: 2rem;
        }

        .nav-links a {
            text-decoration: none;
            color: #333;
            font-weight: 500;
            transition: color 0.3s ease;
        }

        .nav-links a:hover {
            color: #667eea;
        }

        /* Hero Section */
        .hero {
            height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 50%, #f093fb 100%);
            color: white;
            position: relative;
        }

        .hero-content h1 {
            font-family: 'Playfair Display', serif;
            font-size: 4rem;
            margin-bottom: 1rem;
        }

        .hero-content p {
            font-size: 1.3rem;
            margin-bottom: 2rem;
            max-width: 600px;
        }

        /* Sections */
        section {
            padding: 80px 0;
            background: rgba(255, 255, 255, 0.95);
            margin: 20px 0;
        }

        .section-title {
            font-family: 'Playfair Display', serif;
            font-size: 3rem;
            text-align: center;
            margin-bottom: 3rem;
            background: linear-gradient(45deg, #667eea, #764ba2);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        /* About Content - BIG PARAGRAPHS */
        .about-content {
            max-width: 900px;
            margin: 0 auto;
            background: white;
            padding: 40px;
            border-radius: 20px;
            box-shadow: 0 20px 60px rgba(0,0,0,0.1);
        }

        .about-content p {
            font-size: 1.2rem;
            margin-bottom: 25px;
            text-align: justify;
            line-height: 1.9;
            color: #444;
        }

        .highlight-para {
            background: linear-gradient(120deg, #a8edea 0%, #fed6e3 100%);
            padding: 25px;
            border-left: 5px solid #667eea;
            border-radius: 10px;
            margin: 25px 0;
            font-size: 1.25rem;
            font-weight: 500;
        }

        /* AI Future */
        .ai-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
            gap: 2rem;
            margin-top: 3rem;
        }

        .ai-card {
            background: white;
            padding: 2.5rem;
            border-radius: 20px;
            box-shadow: 0 15px 35px rgba(0,0,0,0.1);
            text-align: center;
        }

        .ai-card h3 {
            font-size: 1.5rem;
            margin-bottom: 1rem;
            color: #667eea;
        }

        /* Games */
        .games-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(400px, 1fr));
            gap: 3rem;
            margin-top: 3rem;
        }

        .game-container {
            background: white;
            padding: 2.5rem;
            border-radius: 20px;
            box-shadow: 0 20px 60px rgba(0,0,0,0.1);
            text-align: center;
        }

        /* Tic Tac Toe */
        #tic-tac-toe-board {
            display: grid;
            grid-template-columns: repeat(3, 100px);
            grid-gap: 10px;
            margin: 2rem auto;
        }

        .cell {
            width: 100px;
            height: 100px;
            background: linear-gradient(145deg, #f8f9ff, #e8ecff);
            border: 3px solid #667eea;
            border-radius: 15px;
            font-size: 2.5rem;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s ease;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .cell:hover {
            background: linear-gradient(145deg, #ffffff, #f0f4ff);
            transform: scale(1.05);
        }

        /* Memory Game */
        #memory-board {
            display: grid;
            grid-template-columns: repeat(4, 80px);
            grid-gap: 15px;
            margin: 2rem auto;
        }

        .memory-card {
            width: 80px;
            height: 80px;
            background: linear-gradient(145deg, #667eea, #764ba2);
            border-radius: 15px;
            cursor: pointer;
            transition: all 0.4s ease;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.8rem;
            color: white;
            font-weight: bold;
        }

        .memory-card.flipped {
            background: linear-gradient(145deg, #f093fb, #f5576c);
        }

        .memory-card.matched {
            background: linear-gradient(145deg, #4ecdc4, #44a08d);
            cursor: default;
        }

        /* Buttons */
        .game-btn {
            padding: 12px 25px;
            background: linear-gradient(45deg, #667eea, #764ba2);
            color: white;
            border: none;
            border-radius: 25px;
            cursor: pointer;
            font-size: 1rem;
            font-weight: 600;
            transition: all 0.3s ease;
            margin-top: 1rem;
        }

        .game-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 10px 25px rgba(102, 126, 234, 0.4);
        }

        /* Footer */
        footer {
            background: rgba(0,0,0,0.9);
            color: white;
            text-align: center;
            padding: 3rem 0;
            margin-top: 50px;
        }

        @media (max-width: 768px) {
            .hero-content h1 { font-size: 2.5rem; }
            .section-title { font-size: 2rem; }
            .about-content { padding: 20px; }
            .about-content p { font-size: 1.1rem; }
        }
    </style>
</head>
<body>
    <!-- HEADER -->
    <header>
        <nav class="container">
            <div class="logo">Ashaf Abbas</div>
            <ul class="nav-links">
                <li><a href="#home">Home</a></li>
                <li><a href="#about">About</a></li>
                <li><a href="#future">AI Future</a></li>
                <li><a href="#games">Games</a></li>
            </ul>
        </nav>
    </header>

    <!-- HERO SECTION -->
    <section id="home" class="hero">
        <div class="container">
            <div class="hero-content">
                <h1>Ashaf Abbas</h1>
                <p>Matric from Divisional Model College | Aspiring AI Engineer from CMU | Proud Pakistani</p>
            </div>
        </div>
    </section>

    <!-- ABOUT SECTION - BIG PARAGRAPHS -->
    <section id="about">
        <div class="container">
            <h2 class="section-title">My Academic Journey & Passion</h2>
            <div class="about-content">
                <div class="highlight-para">
                    <strong>My name is Ashaf Abbas. I completed my matriculation from Divisional Model College Faisalabad, Main Campus. I have a strong passion for learning computer science and exploring its vast and ever-evolving fields. I am especially interested in how technology can solve real-world problems and shape the future. My ultimate goal is to become an AI engineer, and I aspire to achieve this by studying at Carnegie Mellon University (CMU), one of the leading institutions in the field of artificial intelligence.</strong>
                </div>

                <p>During my time at Divisional Model College, Main Campus, Faisalabad, I didn't just focus on my studies. I actively participated in various co-curricular activities and earned numerous certificates for both my outstanding academic performance and extracurricular achievements. These certificates are not just pieces of paper to me; they represent my dedication, hard work, and ability to excel in multiple domains simultaneously.</p>

                <p>From science exhibitions and project competitions to debate contests, quiz competitions, and sports events, I immersed myself completely in school life. Each certificate I received was a milestone that motivated me to aim higher. My teachers and principals always recognized my consistent performance and leadership qualities, which has built a strong foundation for my future ambitions in the field of artificial intelligence and computer science.</p>

                <p>Computer science has been my passion since I first touched a computer. The vastness of this field excites me endlessly – machine learning, deep learning, computer vision, natural language processing, robotics, and so much more. I spend hours coding, building projects, and learning new technologies because I genuinely love what I do. My dream is crystal clear: study at Carnegie Mellon University, become a world-class AI engineer, and then return to Pakistan to contribute to making our country a technology powerhouse.</p>

                <p>Pakistan has incredible potential in the technology sector. With our young population, growing startup ecosystem, and strategic location, we are perfectly positioned to become a regional leader in AI and technology. I want to be part of this transformation. I want to create AI solutions that solve Pakistan's real-world problems – from healthcare and agriculture to education and governance. This is my mission, my purpose, and my dream.</p>
            </div>
        </div>
    </section>

    <!-- AI FUTURE SECTION -->
    <section id="future" style="background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);">
        <div class="container">
            <h2 class="section-title">Why AI Has The Brightest Future</h2>
            <div class="ai-grid">
                <div class="ai-card">
                    <h3>🌟 Massive Global Demand</h3>
                    <p>AI market will reach $1.8 trillion by 2030. Every industry needs AI experts. Jobs in AI pay 2-3x more than traditional tech roles.</p>
                </div>
                <div class="ai-card">
                    <h3>🚀 Solving Real Problems</h3>
                    <p>AI can cure diseases, predict natural disasters, optimize agriculture, improve education. It's the technology that changes lives.</p>
                </div>
                <div class="ai-card">
                    <h3>🇵🇰 Perfect for Pakistan</h3>
                    <p>With 64% youth population, Pakistan can lead South Asia in AI. We need engineers like me to build our tech future.</p>
                </div>
                <div class="ai-card">
                    <h3>🎓 CMU = World Leadership</h3>
                    <p>Carnegie Mellon invented modern AI. Studying there = global recognition + skills to serve Pakistan at highest level.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- GAMES SECTION -->
    <section id="games">
        <div class="container">
            <h2 class="section-title">Enjoy Classic Games!</h2>
            <div class="games-grid">
                <!-- TIC TAC TOE -->
                <div class="game-container">
                    <h3>🎮 Tic Tac Toe</h3>
                    <div id="tic-tac-toe-board"></div>
                    <div style="margin-top: 1rem;">
                        <div>Player: <span id="current-player" style="color: #667eea; font-weight: bold;">X</span></div>
                        <div id="game-status" style="color: #666; margin-top: 5px;">Your turn!</div>
                        <button class="game-btn" onclick="resetTicTacToe()">New Game</button>
                    </div>
                </div>

                <!-- MEMORY GAME -->
                <div class="game-container">
                    <h3>🧠 Memory Match</h3>
                    <div id="memory-board"></div>
                    <div style="margin-top: 1rem;">
                        <div>Flips: <span id="flip-count" style="color: #667eea;">0</span></div>
                        <div>Matches: <span id="match-count" style="color: #667eea;">0</span>/8</div>
                        <button class="game-btn" onclick="resetMemoryGame()">New Game</button>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- FOOTER -->
    <footer>
        <div class="container">
            <h3>Ashaf Abbas</h3>
            <p>Future AI Engineer from CMU | Serving Pakistan with Pride</p>
            <p style="margin-top: 1rem; opacity: 0.8;">© 2024 Ashaf Abbas | Made with Passion for Pakistan</p>
        </div>
    </footer>

    <script>
        // ========================================
        // TIC TAC TOE - FULLY FUNCTIONAL
        // ========================================
        let ticTacToeBoard = Array(9).fill(null);
        let currentPlayer = 'X';
        let ticTacToeActive = true;

        const winningCombos = [
            [0,1,2], [3,4,5], [6,7,8], // rows
            [0,3,6], [1,4,7], [2,5,8], // columns
            [0,4,8], [2,4,6] // diagonals
        ];

        function createTicTacToeBoard() {
            const board = document.getElementById('tic-tac-toe-board');
            board.innerHTML = '';
            ticTacToeBoard.forEach((_, index) => {
                const cell = document.createElement('button');
                cell.className = 'cell';
                cell.onclick = () => makeTicTacToeMove(index);
                board.appendChild(cell);
            });
        }

        function makeTicTacToeMove(index) {
            if (ticTacToeBoard[index] !== null || !ticTacToeActive) return;
            
            ticTacToeBoard[index] = currentPlayer;
            document.querySelectorAll('#tic-tac-toe-board .cell')[index].textContent = currentPlayer;
            
            if (checkTicTacToeWinner()) {
                document.getElementById('game-status').textContent = `Player ${currentPlayer} WINS! 🎉`;
                document.getElementById('game-status').style.color = '#4ecdc4';
                ticTacToeActive = false;
                return;
            }
            
            if (!ticTacToeBoard.includes(null)) {
                document.getElementById('game-status').textContent = "It's a DRAW! 🤝";
                document.getElementById('game-status').style.color = '#f093fb';
                ticTacToeActive = false;
                return;
            }
            
            currentPlayer = currentPlayer === 'X' ? 'O' : 'X';
            document.getElementById('current-player').textContent = currentPlayer;
            document.getElementById('game-status').textContent = `Player ${currentPlayer}'s turn!`;
        }

        function checkTicTacToeWinner() {
            return winningCombos.some(combo => 
                combo.every(index => ticTacToeBoard[index] === currentPlayer)
            );
        }

        function resetTicTacToe() {
            ticTacToeBoard = Array(9).fill(null);
            currentPlayer = 'X';
            ticTacToeActive = true;
            document.getElementById('current-player').textContent = 'X';
            document.getElementById('game-status').textContent = "Your turn!";
            document.getElementById('game-status').style.color = '#666';
            createTicTacToeBoard();
        }

        // ========================================
        // MEMORY GAME - FULLY FUNCTIONAL
        // ========================================
        const memorySymbols = ['🐱', '🐶', '🐭', '🐹', '🦊', '🐻', '🐼', '🐨'];
        let memoryCardsState = [];
        let flippedCards = [];
        let matchedPairs = 0;
        let flipCount = 0;
        let canFlip = true;

        function createMemoryGame() {
            const symbols = [...memorySymbols, ...memorySymbols];
            memoryCardsState =
