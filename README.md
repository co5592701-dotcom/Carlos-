# Carlos-
Quiz educativo sobre outubro rosa 
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Quiz Educativo</title>
<style>
  body {
    font-family: Arial, sans-serif;
    background: #ffe6f0;
    margin: 0;
    padding: 0;
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
  }
  .quiz-container {
    background: #fff;
    border-radius: 15px;
    box-shadow: 0 4px 10px rgba(0,0,0,0.2);
    max-width: 500px;
    width: 90%;
    padding: 20px;
    text-align: center;
  }
  .question {
    font-size: 1.2em;
    margin-bottom: 20px;
  }
  .options button {
    display: block;
    width: 100%;
    margin: 10px 0;
    padding: 12px;
    font-size: 1em;
    border: none;
    border-radius: 10px;
    background: #ff99cc;
    color: #fff;
    cursor: pointer;
    transition: background 0.3s;
  }
  .options button:hover {
    background: #ff66aa;
  }
  .score-container {
    font-size: 1.3em;
    margin-top: 20px;
  }
  .restart-btn {
    margin-top: 20px;
    padding: 10px 20px;
    font-size: 1em;
    border: none;
    border-radius: 10px;
    background: #ff3399;
    color: #fff;
    cursor: pointer;
  }
</style>
</head>
<body>
<div class="quiz-container">
  <div id="question-container">
    <div class="question" id="question">Pergunta aparecerá aqui</div>
    <div class="options" id="options"></div>
  </div>
  <div class="score-container" id="score-container" style="display:none;">
    <div id="score"></div>
    <button class="restart-btn" onclick="startQuiz()">Reiniciar Quiz</button>
  </div>
</div>

<script>
const quizData = [
  // Perguntas Infantil (exemplo)
  {question: "Qual a cor do laço do Outubro Rosa?", options: ["Rosa", "Azul", "Verde", "Amarelo"], answer: "Rosa"},
  {question: "O que o Outubro Rosa combate?", options: ["Câncer de mama", "Câncer de pele", "Diabetes", "Gripe"], answer: "Câncer de mama"},
  {question: "Mulheres devem se cuidar de quanto em quanto tempo?", options: ["Todos os anos", "Todos os meses", "Nunca", "A cada 5 anos"], answer: "Todos os anos"},
  // Perguntas Jovem/Adulto (exemplo)
  {question: "Qual exame é usado para detectar câncer de mama?", options: ["Mamografia", "Raio-X", "Ultrassom do coração", "Endoscopia"], answer: "Mamografia"},
  {question: "Idade recomendada para mamografia anual?", options: ["40 anos", "20 anos", "70 anos", "30 anos"], answer: "40 anos"},
  {question: "O autoexame deve ser feito com que frequência?", options: ["Mensal", "Semanal", "Diário", "Nunca"], answer: "Mensal"},
];

let currentQuestion = 0;
let score = 0;

function startQuiz() {
  currentQuestion = 0;
  score = 0;
  document.getElementById('score-container').style.display = 'none';
  document.getElementById('question-container').style.display = 'block';
  showQuestion();
}

function showQuestion() {
  const q = quizData[currentQuestion];
  document.getElementById('question').innerText = q.question;
  const optionsDiv = document.getElementById('options');
  optionsDiv.innerHTML = '';
  q.options.forEach(option => {
    const btn = document.createElement('button');
    btn.innerText = option;
    btn.onclick = () => selectAnswer(option);
    optionsDiv.appendChild(btn);
  });
}

function selectAnswer(option) {
  if(option === quizData[currentQuestion].answer) {
    score++;
  }
  currentQuestion++;
  if(currentQuestion < quizData.length) {
    showQuestion();
  } else {
    showScore();
  }
}

function showScore() {
  document.getElementById('question-container').style.display = 'none';
  document.getElementById('score-container').style.display = 'block';
  const scoreDiv = document.getElementById('score');
  if(score >= 5) {
    scoreDiv.innerText = `Parabéns! Você fez ${score} de ${quizData.length}. Continue se cuidando!`;
  } else {
    scoreDiv.innerText = `Você fez ${score} de ${quizData.length}. Tente novamente e não deixe de se cuidar!`;
  }
}

// Iniciar quiz automaticamente ao abrir
startQuiz();
</script>
</body>
</html>
