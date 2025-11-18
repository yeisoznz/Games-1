<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <title>모바일 스네이크 게임</title>
    <style>
        /* CSS: 기본 스타일 */
        body {
            display: flex;
            flex-direction: column;
            align-items: center;
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 20px;
            background-color: #f0f0f0;
        }

        canvas {
            border: 10px solid #4A4A4A;
            background-color: #E6EE9C;
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
        }

        /* 컨트롤 버튼 영역 스타일 */
        #controls {
            display: grid;
            grid-template-areas:
                ". up ."
                "left . right"
                ". down .";
            width: 200px; /* 버튼 영역의 너비 */
            height: 150px;
            margin-top: 20px;
        }

        .control-btn {
            background-color: #5C6BC0; /* 버튼 색상 */
            color: white;
            border: none;
            padding: 10px;
            font-size: 18px;
            font-weight: bold;
            border-radius: 5px;
            cursor: pointer;
            user-select: none; /* 드래그 방지 */
            box-shadow: 0 3px 0 #3949AB; /* 3D 효과 */
        }
        .control-btn:active {
            box-shadow: 0 1px 0 #3949AB;
            transform: translateY(2px);
        }

        #up-btn    { grid-area: up; }
        #down-btn  { grid-area: down; }
        #left-btn  { grid-area: left; }
        #right-btn { grid-area: right; }
    </style>
</head>
<body>
    <h1 style="color: #333;">🐍 모바일 스네이크</h1>
    <canvas id="gameCanvas" width="400" height="400"></canvas>

    <div id="controls">
        <button id="up-btn" class="control-btn">⬆️</button>
        <button id="left-btn" class="control-btn">⬅️</button>
        <button id="right-btn" class="control-btn">➡️</button>
        <button id="down-btn" class="control-btn">⬇️</button>
    </div>

    <script>
        // JavaScript: 게임 로직
        
        // --- 1. 변수 초기화 및 설정 ---
        const canvas = document.getElementById('gameCanvas');
        const ctx = canvas.getContext('2d');
        const box = 20;
        const canvasSize = canvas.width / box;

        let snake = [];
        snake[0] = { x: 10 * box, y: 10 * box };

        let direction = "RIGHT";
        let score = 0;
        let gameSpeed = 150;
        let game;

        // --- 2. 보조 함수 및 이벤트 리스너 ---

        // 먹이 생성 함수 (이전과 동일)
        function generateFood() {
            let newFood;
            let onSnake;
            do {
                onSnake = false;
                newFood = {
                    x: Math.floor(Math.random() * canvasSize) * box,
                    y: Math.floor(Math.random() * canvasSize) * box
                };
                for (let i = 0; i < snake.length; i++) {
                    if (newFood.x === snake[i].x && newFood.y === snake[i].y) {
                        onSnake = true;
                        break;
                    }
                }
            } while (onSnake);
            return newFood;
        }

        // 충돌 체크 함수 (이전과 동일)
        function collision(head, array) {
            for (let i = 0; i < array.length; i++) {
                if (head.x === array[i].x && head.y === array[i].y) {
                    return true;
                }
            }
            return false;
        }

        let food = generateFood();

        // 3. 방향 설정 함수
        function setDirection(newDirection) {
            if (newDirection === "LEFT" && direction !== "RIGHT") {
                direction = "LEFT";
            } else if (newDirection === "UP" && direction !== "DOWN") {
                direction = "UP";
            } else if (newDirection === "RIGHT" && direction !== "LEFT") {
                direction = "RIGHT";
            } else if (newDirection === "DOWN" && direction !== "UP") {
                direction = "DOWN";
            }
        }

        // 4. 키보드 이벤트 (PC 사용자를 위해 유지)
        document.addEventListener("keydown", (event) => {
            if (event.keyCode === 37) setDirection("LEFT");
            else if (event.keyCode === 38) setDirection("UP");
            else if (event.keyCode === 39) setDirection("RIGHT");
            else if (event.keyCode === 40) setDirection("DOWN");
        });

        // 5. 모바일 버튼 이벤트 (터치 조작)
        document.getElementById('up-btn').addEventListener('click', () => setDirection("UP"));
        document.getElementById('down-btn').addEventListener('click', () => setDirection("DOWN"));
        document.getElementById('left-btn').addEventListener('click', () => setDirection("LEFT"));
        document.getElementById('right-btn').addEventListener('click', () => setDirection("RIGHT"));


        // --- 6. 게임 그리기 및 업데이트 (메인 루프) ---
        function draw() {
            // A. 배경 지우기
            ctx.fillStyle = '#E6EE9C';
            ctx.fillRect(0, 0, canvas.width, canvas.height);

            // B. 뱀 그리기 (이전과 동일)
            for (let i = 0; i < snake.length; i++) {
                ctx.fillStyle = (i === 0) ? '#4CAF50' : '#8BC34A';
                ctx.fillRect(snake[i].x, snake[i].y, box, box);
                ctx.strokeStyle = '#FFFFFF';
                ctx.strokeRect(snake[i].x, snake[i].y, box, box);
            }

            // C. 먹이 그리기 (이전과 동일)
            ctx.fillStyle = '#F44336';
            ctx.beginPath();
            ctx.arc(food.x + box/2, food.y + box/2, box/2, 0, 2 * Math.PI);
            ctx.fill();

            // D. 뱀의 새 머리 위치 계산
            let snakeX = snake[0].x;
            let snakeY = snake[0].y;

            if (direction === "LEFT") snakeX -= box;
            if (direction === "UP") snakeY -= box;
            if (direction === "RIGHT") snakeX += box;
            if (direction === "DOWN") snakeY += box;

            // E. 충돌 및 이동 로직
            if (snakeX === food.x && snakeY === food.y) {
                score++;
                food = generateFood();
            } else {
                snake.pop();
            }

            let newHead = { x: snakeX, y: snakeY };

            // F. 게임 오버 조건 체크
            if (
                snakeX < 0 || snakeX >= canvas.width ||
                snakeY < 0 || snakeY >= canvas.height ||
                collision(newHead, snake)
            ) {
                clearInterval(game);
                
                ctx.fillStyle = "red";
                ctx.font = "50px Arial";
                ctx.fillText("GAME OVER", canvas.width / 2 - 120, canvas.height / 2);
                
                ctx.fillStyle = "black";
                ctx.font = "20px Arial";
                ctx.fillText("최종 점수: " + score, canvas.width / 2 - 50, canvas.height / 2 + 30);
                return;
            }

            snake.unshift(newHead);

            // G. 점수 표시
            ctx.fillStyle = "black";
            ctx.font = "20px Arial";
            ctx.fillText("Score: " + score, 10, 30);
        }

        // 7. 게임 시작
        game = setInterval(draw, gameSpeed);
    </script>
</body>
</html>

