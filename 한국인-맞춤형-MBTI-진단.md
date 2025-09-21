<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>한국인 맞춤형 MBTI 테스트</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+KR:wght@400;500;700&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Noto Sans KR', sans-serif;
        }
        .question-card {
            transition: all 0.3s ease-in-out;
            transform: translateY(20px);
            opacity: 0;
            animation: fadeIn 0.5s forwards;
        }
        @keyframes fadeIn {
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }
        .radio-label:has(input:checked) {
            background-color: #4f46e5;
            color: white;
            border-color: #4f46e5;
        }
        /* Custom scrollbar */
        ::-webkit-scrollbar {
            width: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #1f2937;
        }
        ::-webkit-scrollbar-thumb {
            background: #4b5563;
            border-radius: 4px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #6b7280;
        }
    </style>
</head>
<body class="bg-gray-900 text-white flex items-center justify-center min-h-screen">
    <div id="app" class="w-full max-w-4xl mx-auto p-4 md:p-8 rounded-lg shadow-2xl bg-gray-800 border border-gray-700">

        <!-- Main Menu -->
        <div id="main-menu" class="text-center">
            <h1 class="text-4xl md:text-5xl font-bold text-indigo-400 mb-4">K-MBTI 테스트</h1>
            <p class="text-lg text-gray-300 mb-8">한국인의 정서와 문화를 반영한 MBTI 성격 유형 검사입니다.</p>
            <button id="start-btn" class="bg-indigo-600 hover:bg-indigo-700 text-white font-bold py-3 px-8 rounded-full text-lg transition duration-300 transform hover:scale-105">
                테스트 시작
            </button>
             <p class="text-sm text-gray-500 mt-8">
                본 테스트는 과학적인 근거보다는 재미와 자기 이해를 돕기 위한 목적으로 제작되었습니다.
            </p>
        </div>

        <!-- Test Screen -->
        <div id="test-screen" class="hidden">
            <div class="flex justify-between items-center mb-6">
                <button id="back-to-main" class="bg-gray-700 hover:bg-gray-600 text-white font-bold py-2 px-4 rounded-lg transition duration-300">
                    &larr; 처음으로
                </button>
                <div class="text-2xl font-bold text-indigo-400">
                    <span id="current-question">1</span> / <span id="total-questions">12</span>
                </div>
            </div>
            
            <div class="w-full bg-gray-700 rounded-full h-2.5 mb-6">
                <div id="progress-bar" class="bg-indigo-500 h-2.5 rounded-full" style="width: 0%"></div>
            </div>

            <div id="question-container" class="space-y-6">
                <!-- Questions will be injected here -->
            </div>

            <div class="mt-8 flex justify-end">
                <button id="next-btn" class="bg-indigo-600 hover:bg-indigo-700 text-white font-bold py-3 px-8 rounded-lg text-lg transition duration-300 disabled:bg-gray-500 disabled:cursor-not-allowed" disabled>
                    다음 &rarr;
                </button>
            </div>
        </div>

        <!-- Result Modal -->
        <div id="result-modal" class="hidden fixed inset-0 bg-black bg-opacity-75 flex items-center justify-center p-4 z-50">
            <div class="bg-gray-800 rounded-2xl shadow-xl w-full max-w-2xl max-h-[90vh] p-6 md:p-8 transform transition-all duration-300 scale-95 opacity-0">
                <div class="flex justify-between items-center border-b border-gray-700 pb-4 mb-6">
                    <h2 class="text-3xl font-bold text-indigo-400">당신의 K-MBTI 유형은?</h2>
                    <button id="close-result" class="text-gray-400 hover:text-white text-3xl">&times;</button>
                </div>
                
                <div class="overflow-y-auto max-h-[calc(80vh-180px)] pr-4">
                    <div class="text-center mb-6">
                        <p id="result-type" class="text-5xl md:text-6xl font-extrabold bg-clip-text text-transparent bg-gradient-to-r from-indigo-400 to-purple-500 mb-2"></p>
                        <p id="result-subtitle" class="text-xl md:text-2xl font-semibold text-gray-200"></p>
                    </div>
                    <div id="result-description" class="text-lg text-gray-300 leading-relaxed space-y-4">
                        <!-- Result description will be injected here -->
                    </div>
                </div>

                <div id="gemini-interaction" class="mt-6 pt-6 border-t border-gray-700">
                    <h3 class="text-xl font-bold text-indigo-300 mb-4">Gemini AI와 함께 더 알아보기</h3>
                    <p class="text-gray-400 mb-4">현재 MBTI 결과에 대해 궁금한 점을 Gemini에게 물어보세요. (예: 이 유형의 장단점은?, 추천하는 직업은?)</p>
                    <div class="flex gap-4">
                        <input type="text" id="gemini-prompt" class="flex-grow bg-gray-700 border border-gray-600 rounded-lg py-2 px-4 focus:outline-none focus:ring-2 focus:ring-indigo-500" placeholder="Gemini에게 질문하기...">
                        <button id="gemini-ask-btn" class="bg-purple-600 hover:bg-purple-700 text-white font-bold py-2 px-6 rounded-lg transition duration-300">
                            질문
                        </button>
                    </div>
                    <div id="gemini-result-container" class="mt-4 p-4 bg-gray-900 rounded-lg hidden">
                        <p id="gemini-result-content" class="text-gray-300 whitespace-pre-wrap"></p>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <script>
        const mainMenu = document.getElementById('main-menu');
        const testScreen = document.getElementById('test-screen');
        const startBtn = document.getElementById('start-btn');
        const questionContainer = document.getElementById('question-container');
        const currentQuestionEl = document.getElementById('current-question');
        const totalQuestionsEl = document.getElementById('total-questions');
        const progressBar = document.getElementById('progress-bar');
        const nextBtn = document.getElementById('next-btn');
        const backToMainBtn = document.getElementById('back-to-main');
        
        const resultModal = document.getElementById('result-modal');
        const closeResultBtn = document.getElementById('close-result');
        
        const geminiPrompt = document.getElementById('gemini-prompt');
        const geminiAskBtn = document.getElementById('gemini-ask-btn');
        const geminiResultContainer = document.getElementById('gemini-result-container');
        const geminiResultContent = document.getElementById('gemini-result-content');

        let currentMbtiType = '';

        const questions = [
            { question: "친구가 '밥 한번 먹자'고 할 때 나는?", type: 'J', answers: [{ text: "'언제? 어디서?' 구체적인 약속을 잡는다.", value: 'J' }, { text: "'그래그래~' 하고 일단 넘어간다.", value: 'P' }] },
            { question: "새로운 프로젝트를 시작할 때 나는?", type: 'P', answers: [{ text: "큰 그림부터 그리고 세부사항은 나중에 생각한다.", value: 'N' }, { text: "일단 눈앞에 보이는 일부터 차근차근 시작한다.", value: 'S' }] },
            { question: "주말에 약속이 취소됐다. 나는?", type: 'E', answers: [{ text: "신난다! 바로 다른 친구에게 연락해 약속을 잡는다.", value: 'E' }, { text: "신난다! 집에서 혼자만의 시간을 즐긴다.", value: 'I' }] },
            { question: "친구가 힘든 일이 있다고 털어놓을 때 나는?", type: 'F', answers: [{ text: "'그래서 어떻게 됐는데?' 문제 해결에 집중한다.", value: 'T' }, { text: "'많이 힘들었겠다...' 친구의 감정에 공감한다.", value: 'F' }] },
            { question: "김치찌개를 끓이려고 한다. 나는?", type: 'S', answers: [{ text: "정확한 레시피를 찾아보고 계량해서 끓인다.", value: 'S' }, { text: "대충 눈대중과 감으로 '이정도면 되겠지' 하고 끓인다.", value: 'N' }] },
            { question: "여행 계획을 짤 때 나는?", type: 'J', answers: [{ text: "분 단위로 동선, 맛집, 예산을 정리해야 마음이 편하다.", value: 'J' }, { text: "숙소와 비행기만 예약하고 나머지는 즉흥적으로!", value: 'P' }] },
            { question: "처음 만난 사람과 대화할 때 나는?", type: 'I', answers: [{ text: "상대방이 먼저 말을 걸어주길 기다린다.", value: 'I' }, { text: "먼저 말을 걸며 대화를 주도한다.", value: 'E' }] },
            { question: "일 처리를 할 때 더 중요한 것은?", type: 'T', answers: [{ text: "결과가 좋다면 과정은 상관없다. 효율성이 최고!", value: 'T' }, { text: "팀원들과의 화합과 과정이 결과만큼 중요하다.", value: 'F' }] },
            { question: "어떤 칭찬을 들었을 때 더 기분이 좋은가?", type: 'N', answers: [{ text: "'너 정말 똑똑하다, 통찰력이 있다'는 칭찬", value: 'N' }, { text: "'너 정말 성실하다, 꼼꼼하다'는 칭찬", value: 'S' }] },
            { question: "단체 회식 자리에서 나는?", type: 'E', answers: [{ text: "여기저기 돌아다니며 여러 사람과 이야기한다.", value: 'E' }, { text: "주로 옆자리에 앉은 사람과 깊은 대화를 나눈다.", value: 'I' }] },
            { question: "친구가 약속에 늦었을 때 드는 생각은?", type: 'F', answers: [{ text: "'오는 길에 무슨 일이 있었나?' 걱정부터 된다.", value: 'F' }, { text: "'왜 늦었지?' 이유와 사실이 먼저 궁금하다.", value: 'T' }] },
            { question: "10년 후 내 모습을 상상해보면?", type: 'P', answers: [{ text: "구체적인 계획보다는 '행복하게 살고 있겠지'라고 막연하게 생각한다.", value: 'P' }, { text: "커리어, 재산, 가정 등 구체적인 목표와 계획이 그려진다.", value: 'J' }] },
        ];

        const results = {
            ISTJ: { subtitle: "세상의 소금, K-꼰대", description: "책임감이 강하고 현실적인 당신은 한국 사회의 든든한 버팀목입니다. '나 때는 말이야~'로 시작하는 조언을 즐기지만, 알고 보면 누구보다 조직을 아끼는 따뜻한 마음의 소유자. 원리원칙을 중시하여 가끔 융통성 없다는 소리를 듣지만, 당신의 꼼꼼함과 성실함은 모두가 인정하는 최고의 장점입니다." },
            ISFJ: { subtitle: "조용한 수호자, K-어머니", description: "겸손하고 다정한 당신은 주변 사람들을 살뜰히 챙기는 유형입니다. 나서는 것을 좋아하지 않지만, 맡은 일은 묵묵히 완벽하게 해내죠. 다른 사람의 부탁을 거절하지 못해 속앓이를 하기도 하지만, 당신의 따뜻한 마음과 헌신은 주변을 늘 훈훈하게 만듭니다." },
            INFJ: { subtitle: "예언자, K-선비", description: "높은 이상과 통찰력을 가진 당신은 조용히 세상을 바꾸는 사람입니다. 겉으로는 차분해 보이지만, 내면에는 불타는 열정과 신념이 있죠. 가끔은 너무 깊은 생각에 빠져 현실과 동떨어져 보일 때도 있지만, 당신의 깊이 있는 생각은 많은 사람들에게 영감을 줍니다." },
            INTJ: { subtitle: "전략가, K-기획실장", description: "독립적이고 논리적인 당신은 뛰어난 전략가입니다. 모든 일에 계획을 세우고 최적의 효율을 추구하죠. 차갑고 직설적이라는 오해를 받기도 하지만, 알고 보면 누구보다 목표 지향적이고 유능한 사람입니다. 당신의 머릿속에는 이미 미래를 위한 큰 그림이 그려져 있습니다." },
            ISTP: { subtitle: "만능 재주꾼, K-공대오빠", description: "과묵하지만 손재주가 좋고 상황 판단이 빠른 당신. 말보다는 행동으로 보여주는 스타일입니다. 복잡한 문제를 보면 일단 분해하고 조립하며 해결책을 찾으려 하죠. 무뚝뚝해 보이지만 위기 상황에서 가장 먼저 나서서 문제를 해결하는 해결사입니다." },
            ISFP: { subtitle: "겸손한 예술가, K-음유시인", description: "겸손하고 따뜻한 마음을 가진 당신은 삶의 아름다움을 발견하는 능력이 뛰어납니다. 갈등을 싫어하고 조화로운 관계를 중시하며, 말없이 주변 사람들을 돕습니다. 자신의 감정을 표현하는 데는 서툴지만, 당신의 행동 하나하나에는 깊은 애정이 담겨 있습니다." },
            INFP: { subtitle: "열정적인 중재자, K-문학소녀", description: "낭만적이고 이상주의적인 당신은 따뜻한 마음으로 세상을 이해하려는 사람입니다. 현실적인 문제에는 약할 수 있지만, 당신의 풍부한 상상력과 공감 능력은 팍팍한 세상의 빛과 소금 같은 존재입니다. 마음속에 자신만의 아름다운 세상을 가꾸고 있습니다." },
            INTP: { subtitle: "논리적인 사색가, K-괴짜천재", description: "지적 호기심이 왕성하고 논리적인 당신은 세상의 원리를 파헤치는 것을 즐깁니다. 혼자만의 시간에 아이디어를 탐구하는 것을 좋아하며, 비효율적인 관습이나 규칙에 의문을 제기합니다. 가끔 엉뚱해 보일 수 있지만, 당신의 독창적인 아이디어는 세상을 한 단계 발전시킵니다." },
            ESTP: { subtitle: "모험을 즐기는 사업가, K-인싸", description: "에너지가 넘치고 유머러스한 당신은 어디서나 분위기 메이커 역할을 합니다. 스릴과 재미를 추구하며, 즉흥적인 행동으로 주변을 놀라게 하기도 하죠. 복잡하게 생각하기보다는 일단 부딪혀보는 스타일. 당신의 유쾌함과 대담함은 사람들을 끌어당기는 매력입니다." },
            ESFP: { subtitle: "자유로운 영혼의 연예인, K-광대", description: "사교적이고 낙천적인 당신은 사람들의 관심을 한 몸에 받는 타고난 스타입니다. 현재를 즐기는 것을 가장 중요하게 생각하며, 주변 사람들에게 즐거움을 선사하는 것을 좋아합니다. 당신이 있는 곳은 언제나 웃음과 활기가 넘칩니다." },
            ENFP: { subtitle: "재기발랄한 활동가, K-오지라퍼", description: "열정적이고 상상력이 풍부한 당신은 사람들과의 교류에서 에너지를 얻습니다. 새로운 가능성을 탐험하는 것을 좋아하며, 특유의 친화력으로 금세 사람들과 친해집니다. '이거 재밌겠다!' 싶으면 일단 시작하고 보는 당신의 열정은 주변에도 긍정적인 에너지를 전파합니다." },
            ENTP: { subtitle: "뜨거운 논쟁을 즐기는 변론가, K-토론부장", description: "두뇌 회전이 빠르고 재치 있는 당신은 논쟁을 통해 지적인 자극을 얻는 것을 즐깁니다. 기존의 틀을 깨는 것을 두려워하지 않으며, 똑똑하고 박식한 사람과의 대화를 좋아합니다. 당신의 날카로운 질문은 안주하려는 조직에 건강한 긴장감을 불어넣습니다." },
            ESTJ: { subtitle: "엄격한 관리자, K-부장님", description: "현실적이고 추진력이 강한 당신은 조직을 이끄는 데 탁월한 능력을 보입니다. 한번 목표를 정하면 끝까지 밀어붙이는 뚝심을 가졌죠. '일단 해!'를 외치며 팀원들을 독려하지만, 뒤에서는 묵묵히 책임지는 츤데레 리더입니다." },
            ESFJ: { subtitle: "친선도모형, K-반장", description: "사교적이고 인정 많은 당신은 주변 사람들을 챙기는 데서 행복을 느낍니다. 다른 사람의 감정을 잘 살피고, 조직의 화합을 중요하게 생각하죠. '우리 같이 잘해보자!'며 사람들을 독려하는 당신은 타고난 커뮤니티 빌더입니다." },
            ENFJ: { subtitle: "정의로운 사회운동가, K-학생회장", description: "카리스마와 이상을 겸비한 당신은 사람들을 이끌어 더 나은 세상을 만들고자 합니다. 다른 사람의 잠재력을 발견하고 성장하도록 돕는 데서 큰 보람을 느끼죠. 당신의 연설은 사람들의 마음을 움직이는 특별한 힘이 있습니다." },
            ENTJ: { subtitle: "대담한 통솔자, K-대기업회장", description: "타고난 리더십과 비전을 가진 당신은 도전을 두려워하지 않는 전략가입니다. 장기적인 목표를 세우고, 이를 달성하기 위해 사람들을 조직하고 이끄는 데 능숙합니다. '안 되면 되게 하라'는 당신의 신념은 불가능도 가능으로 만듭니다." },
        };

        let currentQuestionIndex = 0;
        let answers = {};

        function showMainMenu() {
            mainMenu.classList.remove('hidden');
            testScreen.classList.add('hidden');
            resetTest();
        }
        
        function startTest() {
            mainMenu.classList.add('hidden');
            testScreen.classList.remove('hidden');
            currentQuestionIndex = 0;
            answers = {};
            displayQuestion();
        }

        function resetTest() {
            currentQuestionIndex = 0;
            answers = {};
            progressBar.style.width = '0%';
            nextBtn.disabled = true;
        }

        function displayQuestion() {
            const question = questions[currentQuestionIndex];
            questionContainer.innerHTML = ''; // Clear previous question

            const card = document.createElement('div');
            card.className = 'question-card bg-gray-700 p-6 rounded-lg shadow-md';
            
            const questionText = document.createElement('p');
            questionText.className = 'text-2xl font-semibold mb-6 text-center';
            questionText.textContent = `Q${currentQuestionIndex + 1}. ${question.question}`;
            card.appendChild(questionText);

            const answersDiv = document.createElement('div');
            answersDiv.className = 'space-y-4';

            question.answers.forEach((answer, index) => {
                const label = document.createElement('label');
                label.className = 'radio-label block w-full text-left p-4 border-2 border-gray-600 rounded-lg cursor-pointer transition duration-200 hover:border-indigo-500';
                
                const radio = document.createElement('input');
                radio.type = 'radio';
                radio.name = `question-${currentQuestionIndex}`;
                radio.value = answer.value;
                radio.className = 'hidden';
                radio.onchange = () => handleAnswer(answer.value);

                label.appendChild(radio);
                label.append(answer.text);
                answersDiv.appendChild(label);
            });
            
            card.appendChild(answersDiv);
            questionContainer.appendChild(card);
            
            updateProgress();
        }

        function handleAnswer(value) {
            answers[currentQuestionIndex] = value;
            nextBtn.disabled = false;
        }

        function updateProgress() {
            const progress = ((currentQuestionIndex + 1) / questions.length) * 100;
            progressBar.style.width = `${progress}%`;
            currentQuestionEl.textContent = currentQuestionIndex + 1;
            totalQuestionsEl.textContent = questions.length;
        }

        function nextQuestion() {
            if (answers[currentQuestionIndex] === undefined) return;

            if (currentQuestionIndex < questions.length - 1) {
                currentQuestionIndex++;
                displayQuestion();
                nextBtn.disabled = true;
            } else {
                calculateResult();
            }
        }

        function calculateResult() {
            let scores = { E: 0, I: 0, S: 0, N: 0, T: 0, F: 0, J: 0, P: 0 };
            
            Object.values(answers).forEach(answer => {
                if (scores.hasOwnProperty(answer)) {
                    scores[answer]++;
                }
            });

            let resultType = '';
            resultType += scores.E >= scores.I ? 'E' : 'I';
            resultType += scores.S >= scores.N ? 'S' : 'N';
            resultType += scores.T >= scores.F ? 'T' : 'F';
            resultType += scores.J >= scores.P ? 'J' : 'P';
            
            displayResult(resultType);
        }

        function displayResult(type) {
            currentMbtiType = type; // Store type for Gemini
            geminiResultContainer.classList.add('hidden'); // Reset Gemini UI
            geminiResultContent.innerHTML = '';

            const resultData = results[type];
            document.getElementById('result-type').textContent = type;
            document.getElementById('result-subtitle').textContent = resultData.subtitle;
            document.getElementById('result-description').innerHTML = resultData.description;

            resultModal.classList.remove('hidden');
            setTimeout(() => {
                resultModal.querySelector('div').classList.remove('scale-95', 'opacity-0');
            }, 10);
        }

        function closeResult() {
            resultModal.querySelector('div').classList.add('scale-95', 'opacity-0');
            setTimeout(() => {
                resultModal.classList.add('hidden');
                showMainMenu();
            }, 300);
        }

        startBtn.addEventListener('click', startTest);
        nextBtn.addEventListener('click', nextQuestion);
        backToMainBtn.addEventListener('click', showMainMenu);
        closeResultBtn.addEventListener('click', closeResult);
        
        geminiAskBtn.addEventListener('click', () => {
            const prompt = geminiPrompt.value;
            if (!prompt || !currentMbtiType) return;
            
            geminiResultContainer.classList.remove('hidden');
            geminiResultContent.textContent = '답변을 생성중입니다...';

            // This is a mock Gemini API call. In a real application, you would
            // make a fetch request to the Gemini API here.
            setTimeout(() => { 
                 const geminiResponses = {
                    "장단점": `**${currentMbtiType} 유형의 장점:**\n${results[currentMbtiType].description.split('.')[0]}.\n\n**${currentMbtiType} 유형의 단점:**\n상황에 따라 융통성이 부족해 보이거나, 너무 이상을 추구하여 현실적인 문제를 간과하는 경향이 있을 수 있습니다.`,
                    "직업": `**${currentMbtiType} 유형에게 추천하는 직업:**\n${currentMbtiType}의 특성을 살릴 수 있는 직업으로는 **(해당 유형의 강점을 발휘할 수 있는 직업 2-3가지)** 등이 있습니다. 이 유형은 체계적이고 논리적인 접근이 필요하거나, 사람들을 돕고 영감을 주는 역할에서 뛰어난 능력을 발휘할 수 있습니다.`,
                    "궁합": `**${currentMbtiType} 유형과 잘 맞는 궁합:**\n일반적으로 **(상호 보완적인 유형)**과 좋은 관계를 형성할 수 있습니다. 서로의 부족한 점을 채워주며 안정적인 관계를 만들어갈 수 있습니다. 하지만 MBTI는 참고 자료일 뿐, 가장 중요한 것은 서로에 대한 이해와 존중입니다.`,
                };
                
                let response = `죄송합니다. 해당 질문에 대한 답변을 찾을 수 없습니다. '장단점', '직업', '궁합'과 같은 키워드를 사용하여 질문해보세요.`;
                if(prompt.includes('장단점')) response = geminiResponses['장단점'];
                else if(prompt.includes('직업')) response = geminiResponses['직업'];
                else if(prompt.includes('궁합')) response = geminiResponses['궁합'];
                
                geminiResultContent.textContent = response;
                geminiPrompt.value = '';
            }, 1500);
        });

        geminiPrompt.addEventListener('keyup', (e) => {
            if (e.key === 'Enter') {
                geminiAskBtn.click();
            }
        });
    </script>
</body>
</html>

