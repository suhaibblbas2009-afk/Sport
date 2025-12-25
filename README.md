<!DOCTYPE html>
<html lang="ku" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>یاریی وەرزشی شاهانە | Sports Quiz Premium</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+Arabic:wght@300;400;600;700&display=swap" rel="stylesheet">
    <style>
        :root {
            --gold: #d4af37;
            --royal-black: #0a0a0b;
        }

        body {
            font-family: 'Noto Sans Arabic', sans-serif;
            background-color: var(--royal-black);
            background-image: 
                radial-gradient(circle at 15% 15%, rgba(212, 175, 55, 0.08) 0%, transparent 30%),
                radial-gradient(circle at 85% 85%, rgba(212, 175, 55, 0.08) 0%, transparent 30%);
            color: #f0f0f0;
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0;
        }

        .premium-card {
            background: rgba(255, 255, 255, 0.03);
            backdrop-filter: blur(20px);
            border: 1px solid rgba(212, 175, 55, 0.2);
            border-radius: 28px;
            box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.8);
        }

        .gold-text {
            background: linear-gradient(to bottom right, #fbf5b7 0%, #d4af37 50%, #996515 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .option-btn {
            background: rgba(255, 255, 255, 0.02);
            border: 1px solid rgba(255, 255, 255, 0.1);
            transition: all 0.3s ease;
        }

        .option-btn:hover:not(:disabled) {
            background: rgba(212, 175, 55, 0.1);
            border-color: var(--gold);
            transform: scale(1.02);
        }

        .option-btn.correct {
            background: rgba(34, 197, 94, 0.2) !important;
            border-color: #22c55e !important;
            color: #4ade80 !important;
        }

        .option-btn.wrong {
            background: rgba(239, 68, 68, 0.2) !important;
            border-color: #ef4444 !important;
            color: #f87171 !important;
        }

        .gold-gradient-btn {
            background: linear-gradient(135deg, #d4af37 0%, #996515 100%);
            color: #000;
            font-weight: 700;
            box-shadow: 0 10px 20px rgba(153, 101, 21, 0.3);
        }

        .progress-bar {
            height: 4px;
            background: linear-gradient(90deg, #996515, #d4af37);
            transition: width 0.6s ease;
        }

        .animate-in {
            animation: fadeIn 0.6s ease forwards;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }
    </style>
</head>
<body class="p-4">

    <div id="game-container" class="w-full max-w-xl">
        <!-- Start Screen -->
        <div id="start-screen" class="premium-card p-10 text-center animate-in">
            <h1 class="text-5xl font-bold mb-6 gold-text italic">یاریی شاهانە</h1>
            <p class="text-gray-400 mb-10 text-lg">٣٠ پرسیاری وەرزشی بۆ دیاریکردنی ئاستی زانیارییەکانت بە دیزاینێکی بێ وێنە.</p>
            <button onclick="startGame()" class="gold-gradient-btn w-full py-5 rounded-2xl text-xl hover:opacity-90 transition-all">دەستپێکردنی یاری</button>
        </div>

        <!-- Quiz Screen -->
        <div id="quiz-screen" class="premium-card p-8 hidden">
            <div class="flex justify-between items-center mb-6">
                <span id="question-counter" class="text-xs tracking-widest text-gold uppercase">پرسیار ٠١ / ٣٠</span>
                <span id="score-display" class="bg-white/5 px-4 py-1 rounded-full border border-gold/30 text-gold font-bold">٠</span>
            </div>

            <div class="w-full bg-white/5 h-[2px] mb-8 rounded-full overflow-hidden">
                <div id="progress-bar" class="progress-bar" style="width: 0%"></div>
            </div>

            <h2 id="question-text" class="text-2xl font-semibold text-white text-right leading-relaxed mb-8 min-h-[80px]"></h2>

            <div id="options-grid" class="space-y-4 mb-8"></div>

            <div id="controls" class="hidden">
                <button onclick="goToNext()" class="gold-gradient-btn w-full py-4 rounded-xl text-lg flex items-center justify-center gap-2">
                    بەردەوامبە
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 5l7 7-7 7M5 5l7 7-7 7"></path></svg>
                </button>
            </div>
        </div>

        <!-- Result Screen -->
        <div id="result-screen" class="premium-card p-12 text-center hidden animate-in">
            <h2 class="text-gold text-sm tracking-widest mb-2 uppercase">ئەنجامی کۆتایی</h2>
            <div id="final-score" class="text-8xl font-bold gold-text mb-6">٠</div>
            <p id="feedback-text" class="text-xl text-gray-300 mb-10"></p>
            <button onclick="location.reload()" class="gold-gradient-btn w-full py-4 rounded-xl">دووبارە دەستپێکردنەوە</button>
        </div>
    </div>

    <script>
        const questions = [
            { q: "یاریزان مێسی خەڵکی کام وڵاتەیە؟", a: ["بەڕازیل", "ئەرژەنتین", "ئیسپانیا", "فەرەنسا"], c: 1 },
            { q: "چەند یاریزان لەناو یاریگای تۆپی پێدا هەن بۆ یەک تیم؟", a: ["١٠", "٩", "١١", "١٢"], c: 2 },
            { q: "کێ بە 'پاشای تۆپی پێ' ناسراوە؟", a: ["مارادۆنا", "ڕۆناڵدۆ", "پێلێ", "زیدان"], c: 2 },
            { q: "مۆندیالی ٢٠٢٢ لە کام وڵات بەڕێوەچوو؟", a: ["قەتەر", "سعودیە", "ئیمارات", "کوەیت"], c: 0 },
            { q: "نازناوی یانەی ڕیاڵ مەدرید چییە؟", a: ["بلۆگرانا", "مێرێنگی", "شەیتانە سوورەکان", "بایەرن"], c: 1 },
            { q: "یاریی کلاسیکۆ لە نێوان کام دوو تیمەیە؟", a: ["ڕیاڵ و میلان", "بارسا و یوڤێنتوس", "ڕیاڵ مەدرید و بەرشەلۆنە", "لیڤەرپوول"], c: 2 },
            { q: "درێژی کاتی یاریی تۆپی پێ بەبێ کاتی زیادکراو؟", a: ["٦٠", "٨٠", "٩٠", "١٠٠"], c: 2 },
            { q: "تۆپی ئاڵتونی (Ballon d'Or) بۆ کێیە؟", a: ["گۆڵپارێز", "یاریزان", "ڕاهێنەر", "هاندەر"], c: 1 },
            { q: "کام وڵات زۆرترین جار مۆندیالی بردۆتەوە؟", a: ["ئەڵمانیا", "ئیتاڵیا", "بەڕازیل", "ئەرژەنتین"], c: 2 },
            { q: "کریستیانۆ ڕۆناڵدۆ ئێستا لە کام تیم یاری دەکات؟", a: ["نەسر", "هیلال", "مانچستەر", "یوڤێنتوس"], c: 0 },
            { q: "یاری باسکە چەند یاریزانن لە ناو یاریگا بۆ یەک تیم؟", a: ["٥", "٦", "٧", "١١"], c: 0 },
            { q: "گۆڵپارێزی مێژوویی ئیتاڵیا کێیە؟", a: ["نۆیەر", "بوفۆن", "کاسیاس", "خان"], c: 1 },
            { q: "یاری تێنس چەند جۆری سەرەکی هەیە؟", a: ["تاک و جووت", "تەنها تاک", "تەنها سێ کەسی", "کۆمەڵ"], c: 0 },
            { q: "کام یاریزان بە 'CR7' ناسراوە؟", a: ["ڕۆناڵدینیۆ", "پێلێ", "کریستیانۆ ڕۆناڵدۆ", "نیمار"], c: 2 },
            { q: "ئۆڵۆمپیاد چەند ساڵ جارێک دەکرێت؟", a: ["٢ ساڵ", "٣ ساڵ", "٤ ساڵ", "٥ ساڵ"], c: 2 },
            { q: "ڕاهێنەری مێژوویی مانچستەر یونایتد؟", a: ["گواردیۆلا", "مۆرینیۆ", "ئەلێکس فێرگسۆن", "کلۆپ"], c: 2 },
            { q: "یاریگا بەناوبانگەکەی بەرشەلۆنە ناوی چییە؟", a: ["سانتیاگۆ", "کامپ نو", "ئۆڵد ترافۆرد", "ئانفیڵد"], c: 1 },
            { q: "ڕەنگی کارتی سوور واتای چییە؟", a: ["ئاگادارکردنەوە", "گۆڕانکاری", "دەرکردن", "پشوو"], c: 2 },
            { q: "کێ خێراترین پیاوی جیهانە لە ڕاکردندا؟", a: ["یوساین بۆڵت", "تایسۆن گای", "بێژەن", "مێسی"], c: 0 },
            { q: "یاری فۆرمێلا ١ تایبەتە بە چی؟", a: ["ئەسپ", "پاسکیل", "ئۆتۆمبێل", "فڕۆکە"], c: 2 },
            { q: "لە یاری بالە چەند یاریزان لە ناو یاریگا هەن؟", a: ["٤", "٥", "٦", "٨"], c: 2 },
            { q: "نازناوی هەڵبژاردەی ئیسپانیا چییە؟", a: ["ماتادۆر", "کۆکۆ", "شێرەکان", "هەڵۆکان"], c: 0 },
            { q: "کێ گۆڵکاری مێژوویی مۆندیالە؟", a: ["ڕۆناڵدۆ", "کڵۆزە", "مۆلەر", "پێلێ"], c: 1 },
            { q: "یاری فێراری لە کام وەرزشدایە؟", a: ["مەلەوانی", "پێشبڕکێی ئۆتۆمبێل", "گۆڵف", "تێنس"], c: 1 },
            { q: "لە کام وڵات یاری کریکێت زۆر بەناوبانگە؟", a: ["بەڕازیل", "هیندستان", "ئیتاڵیا", "میسر"], c: 1 },
            { q: "گۆڵف چەند کونی هەیە لە یاریگایەکی ستاندارددا؟", a: ["٩", "١٢", "١٨", "٢٤"], c: 2 },
            { q: "یاری مەلەوانی لە ئۆڵۆمپیاد هەیە؟", a: ["نەخێر", "بەڵێ", "تەنها هاوین", "تەنها پیاوان"], c: 1 },
            { q: "تایگەر وودز یاریزانی چ وەرزشێکە؟", a: ["تێنس", "باسکە", "گۆڵف", "بۆکسێن"], c: 2 },
            { q: "کێ 'محەمەد عەلی کلای' بوو؟", a: ["باسکە", "بۆکسێن", "ڕاکەر", "مەلەوان"], c: 1 },
            { q: "چەند گێم لە یاری تۆپی پێدا هەیە؟", a: ["١", "٢", "٣", "٤"], c: 1 }
        ];

        let currentIdx = 0;
        let score = 0;
        let answered = false;

        function startGame() {
            document.getElementById('start-screen').classList.add('hidden');
            document.getElementById('quiz-screen').classList.remove('hidden');
            loadQuestion();
        }

        function loadQuestion() {
            answered = false;
            document.getElementById('controls').classList.add('hidden');
            const q = questions[currentIdx];
            document.getElementById('question-text').innerText = q.q;
            document.getElementById('question-counter').innerText = `پرسیار ${String(currentIdx + 1).padStart(2, '0')} / ٣٠`;
            document.getElementById('progress-bar').style.width = `${(currentIdx / questions.length) * 100}%`;
            
            const grid = document.getElementById('options-grid');
            grid.innerHTML = '';
            q.a.forEach((opt, i) => {
                const btn = document.createElement('button');
                btn.className = "option-btn w-full p-5 rounded-2xl text-right text-gray-200 outline-none font-medium";
                btn.innerText = opt;
                btn.onclick = () => selectOption(i, btn);
                grid.appendChild(btn);
            });
        }

        function selectOption(idx, btn) {
            if (answered) return;
            answered = true;
            const correct = questions[currentIdx].c;
            const allBtns = document.querySelectorAll('.option-btn');

            if (idx === correct) {
                score++;
                btn.classList.add('correct');
                document.getElementById('score-display').innerText = score;
            } else {
                btn.classList.add('wrong');
                allBtns[correct].classList.add('correct');
            }
            document.getElementById('controls').classList.remove('hidden');
            allBtns.forEach(b => b.disabled = true);
        }

        function goToNext() {
            currentIdx++;
            if (currentIdx < questions.length) loadQuestion();
            else showResult();
        }

        function showResult() {
            document.getElementById('quiz-screen').classList.add('hidden');
            document.getElementById('result-screen').classList.remove('hidden');
            document.getElementById('final-score').innerText = score;
            
            let feedback = "";
            if (score === 30) feedback = "تۆ ئەفسانەی جیهانی وەرزشیت! 👑";
            else if (score >= 20) feedback = "ئاستێکی زۆر نایابت هەبوو، دەستخۆش! ✨";
            else if (score >= 10) feedback = "زانیاریت باشە، بەڵام هەوڵی زیاتر بدە. 🕯️";
            else feedback = "دووبارە هەوڵ بدەرەوە بۆ ئەنجامی باشتر. 🏹";
            
            document.getElementById('feedback-text').innerText = feedback;
        }
    </script>
</body>
</html>


