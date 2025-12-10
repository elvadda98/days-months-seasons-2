<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Time Master Challenge – Days, Months & Seasons</title>
  <style>
    * {
      box-sizing: border-box;
      font-family: "Trebuchet MS", system-ui, sans-serif;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      margin: 0;
      padding: 0;
      background: radial-gradient(circle at top, #1a237e 0%, #02020a 50%, #000000 100%);
      color: #e0e0e0;
    }

    header {
      text-align: center;
      padding: 20px 10px 10px;
    }

    h1 {
      margin: 0;
      font-size: 2.4rem;
      color: #69f0ae;
      text-shadow: 0 0 8px rgba(105, 240, 174, 0.8);
      letter-spacing: 1px;
    }

    .subtitle {
      margin-top: 8px;
      font-size: 1.05rem;
      color: #b0bec5;
    }

    .container {
      max-width: 960px;
      margin: 0 auto 40px;
      padding: 0 15px 30px;
    }

    /* Slide layout */
    .slides-wrapper {
      position: relative;
      margin-top: 10px;
    }

    .slide {
      display: none;
      padding: 20px;
      border-radius: 18px;
      background: linear-gradient(135deg, rgba(2, 0, 36, 0.85), rgba(25, 25, 112, 0.9));
      border: 1px solid rgba(120, 144, 156, 0.7);
      box-shadow: 0 0 20px rgba(0, 255, 255, 0.2);
      min-height: 320px;
    }

    .slide.active {
      display: block;
    }

    .slide h2 {
      margin-top: 0;
      font-size: 1.6rem;
      color: #80d8ff;
      text-shadow: 0 0 6px rgba(128, 216, 255, 0.7);
    }

    .slide-description {
      margin-bottom: 12px;
      font-size: 0.97rem;
      color: #cfd8dc;
    }

    .slide-indicator {
      text-align: center;
      margin: 15px 0 5px;
      font-weight: bold;
      color: #ffea00;
      text-shadow: 0 0 6px rgba(255, 234, 0, 0.7);
    }

    /* Navigation */
    .nav-bar {
      display: flex;
      justify-content: center;
      align-items: center;
      gap: 10px;
      margin-bottom: 15px;
    }

    .btn {
      border: none;
      border-radius: 20px;
      padding: 8px 16px;
      font-size: 0.95rem;
      cursor: pointer;
      margin: 3px 2px;
      transition: transform 0.1s, box-shadow 0.1s, background 0.2s, color 0.2s;
      font-weight: 600;
      letter-spacing: 0.5px;
    }

    .btn-neon-primary {
      background: #00e5ff;
      color: #000;
      box-shadow: 0 0 10px rgba(0, 229, 255, 0.7);
    }

    .btn-neon-primary:hover {
      background: #18ffff;
      transform: translateY(-1px);
      box-shadow: 0 0 16px rgba(24, 255, 255, 0.8);
    }

    .btn-neon-secondary {
      background: #ff4081;
      color: #000;
      box-shadow: 0 0 10px rgba(255, 64, 129, 0.7);
    }

    .btn-neon-secondary:hover {
      background: #ff80ab;
      transform: translateY(-1px);
      box-shadow: 0 0 16px rgba(255, 128, 171, 0.85);
    }

    .btn-ghost {
      background: transparent;
      border: 1px solid #90a4ae;
      color: #cfd8dc;
      box-shadow: none;
      font-size: 0.9rem;
      padding: 6px 12px;
    }

    .btn-ghost:hover {
      background: rgba(144, 164, 174, 0.2);
    }

    .btn-disabled {
      opacity: 0.35;
      cursor: default;
      box-shadow: none;
      transform: none;
    }

    .feedback {
      margin-top: 10px;
      min-height: 22px;
      font-weight: bold;
      text-shadow: 0 0 6px rgba(0, 0, 0, 0.7);
    }

    .correct {
      color: #69f0ae;
    }

    .incorrect {
      color: #ff5252;
    }

    .hint-text {
      font-size: 0.88rem;
      color: #90caf9;
    }

    .center {
      text-align: center;
    }

    /* Slide 1 – Calendar Logic Puzzle (B difficulty) */
    .puzzle-box {
      border-radius: 16px;
      padding: 12px 15px;
      background: rgba(13, 71, 161, 0.4);
      border: 1px solid rgba(129, 212, 250, 0.7);
      margin-bottom: 12px;
    }

    .puzzle-text {
      font-size: 0.97rem;
    }

    .day-buttons {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
      justify-content: center;
      margin-top: 10px;
    }

    /* Slide 2 – Date & Season Jump (C difficulty) */
    .info-line {
      font-size: 1rem;
      margin: 5px 0;
    }

    .choice-row {
      display: flex;
      justify-content: center;
      flex-wrap: wrap;
      gap: 8px;
      margin: 8px 0;
    }

    /* Slide 3 – Hidden Rule Sequence (C difficulty) */
    .sequence-box {
      border-radius: 14px;
      padding: 12px;
      background: rgba(49, 27, 146, 0.5);
      border: 1px solid rgba(179, 157, 219, 0.8);
      margin-bottom: 10px;
    }

    .sequence-text {
      font-size: 1.1rem;
      text-align: center;
      margin-bottom: 5px;
    }

    .sequence-label {
      font-size: 0.86rem;
      text-align: center;
      color: #b39ddb;
    }

    /* Slide 4 – Story Problems (C difficulty) */
    .story-box {
      border-radius: 16px;
      padding: 12px 15px;
      background: rgba(0, 121, 107, 0.5);
      border: 1px solid rgba(128, 203, 196, 0.8);
      margin-bottom: 10px;
    }

    .story-text {
      font-size: 0.95rem;
      margin-bottom: 10px;
    }

    input[type="text"], input[type="number"] {
      padding: 5px 7px;
      border-radius: 6px;
      border: 1px solid #90a4ae;
      background: rgba(2, 18, 24, 0.8);
      color: #e0f7fa;
      min-width: 140px;
      font-size: 0.95rem;
    }

    input[type="text"]:focus, input[type="number"]:focus {
      outline: none;
      border-color: #18ffff;
      box-shadow: 0 0 8px rgba(24, 255, 255, 0.7);
    }

    @media (max-width: 600px) {
      .slide {
        padding: 15px;
      }
      .btn {
        padding: 6px 12px;
        font-size: 0.9rem;
      }
    }
  </style>
</head>
<body>

<header>
  <h1>Time Master Challenge</h1>
  <p class="subtitle">Hard mode – days, months and seasons all together! 🔮</p>
</header>

<div class="container">
  <div class="nav-bar">
    <button id="prevSlide" class="btn btn-neon-secondary">⬅ Previous</button>
    <div id="slideIndicator" class="slide-indicator">Slide 1 of 4</div>
    <button id="nextSlide" class="btn btn-neon-primary">Next ➡</button>
  </div>

  <div class="slides-wrapper">
    <!-- SLIDE 1: Calendar Logic Puzzle (Difficulty B) -->
    <section class="slide active" data-slide="0">
      <h2>Slide 1 – Calendar Jump Puzzle (Logic)</h2>
      <p class="slide-description">
        If you know the day of the 1st of a month, can you jump to another date in the same month?
        Leggi bene il testo e scegli il giorno giusto.
      </p>

      <div class="puzzle-box">
        <p class="puzzle-text" id="calPuzzleText"></p>
      </div>

      <div class="day-buttons" id="calDayButtons"></div>

      <div class="center" style="margin-top: 10px;">
        <button id="calNew" class="btn btn-ghost">New puzzle 🔁</button>
      </div>

      <div id="calFeedback" class="feedback"></div>
      <p class="hint-text center">Hint: Count how many days you move from the 1st to the target date.</p>
    </section>

    <!-- SLIDE 2: Date & Season Jump (Difficulty C) -->
    <section class="slide" data-slide="1">
      <h2>Slide 2 – Time Travel: Day + Season</h2>
      <p class="slide-description">
        Now we move in time! Oggi conosci il giorno, il mese e la data. Dopo <strong>N</strong> giorni,
        devi dire <em>che giorno della settimana</em> sarà e in <em>quale stagione</em> saremo (emisfero nord).
      </p>

      <div class="puzzle-box">
        <p class="puzzle-text" id="jumpText"></p>
      </div>

      <div class="info-line center">Choose the future <strong>day of the week</strong>:</div>
      <div class="choice-row" id="jumpDayChoices"></div>

      <div class="info-line center" style="margin-top:8px;">Choose the future <strong>season</strong>:</div>
      <div class="choice-row" id="jumpSeasonChoices"></div>

      <div class="center" style="margin-top: 10px;">
        <button id="jumpCheck" class="btn btn-neon-primary">Check answer ✅</button>
        <button id="jumpNew" class="btn btn-ghost">New puzzle 🔁</button>
      </div>

      <div id="jumpFeedback" class="feedback"></div>
      <p class="hint-text center">Hint: First jump the days (7-day cycle), then move along the months and find the season.</p>
    </section>

    <!-- SLIDE 3: Hidden Rule Sequence (Difficulty C) -->
    <section class="slide" data-slide="2">
      <h2>Slide 3 – Secret Rule Sequence</h2>
      <p class="slide-description">
        Ogni sequenza ha una regola nascosta (giorni, mesi o stagioni). Guarda la sequenza e scegli l’elemento corretto
        che viene dopo. The pattern is not always “next in order” – sometimes it skips or mixes!
      </p>

      <div class="sequence-box">
        <p class="sequence-label">Sequence:</p>
        <p class="sequence-text" id="seqText"></p>
      </div>

      <div class="center" style="margin-bottom: 6px;">
        <span class="hint-text" id="seqHint"></span>
      </div>

      <div class="choice-row" id="seqOptions"></div>

      <div class="center" style="margin-top: 10px;">
        <button id="seqCheck" class="btn btn-neon-primary">Check answer ✅</button>
        <button id="seqNew" class="btn btn-ghost">New sequence 🔁</button>
      </div>

      <div id="seqFeedback" class="feedback"></div>
    </section>

    <!-- SLIDE 4: Story Problem Lab (Difficulty C) -->
    <section class="slide" data-slide="3">
      <h2>Slide 4 – Story Problem Lab</h2>
      <p class="slide-description">
        Leggi il problema con calma. You must think about days, months and seasons together. Then write <strong>one</strong> answer in English.
      </p>

      <div class="story-box">
        <p class="story-text" id="storyText"></p>
      </div>

      <div class="center" style="margin-bottom: 8px;">
        <input type="text" id="storyAnswer" placeholder="Type your answer here..." />
      </div>

      <div class="center">
        <button id="storyCheck" class="btn btn-neon-primary">Check answer ✅</button>
        <button id="storyNew" class="btn btn-ghost">New problem 🔁</button>
      </div>

      <div id="storyFeedback" class="feedback"></div>
      <p class="hint-text center">Answer can be a <strong>day</strong>, a <strong>month</strong>, a <strong>season</strong> or a <strong>number</strong> (days).</p>
    </section>
  </div>
</div>

<script>
  // ==============================
  // CORE DATA
  // ==============================
  const days = ["Monday","Tuesday","Wednesday","Thursday","Friday","Saturday","Sunday"];
  const months = [
    "January","February","March","April","May","June",
    "July","August","September","October","November","December"
  ];
  const monthLengths = {
    "January": 31,
    "February": 28, // non-leap year
    "March": 31,
    "April": 30,
    "May": 31,
    "June": 30,
    "July": 31,
    "August": 31,
    "September": 30,
    "October": 31,
    "November": 30,
    "December": 31
  };

  const seasons = ["Winter","Spring","Summer","Autumn"];

  function getSeasonForMonth(monthName) {
    // Northern Hemisphere mapping
    switch (monthName) {
      case "December":
      case "January":
      case "February":
        return "Winter";
      case "March":
      case "April":
      case "May":
        return "Spring";
      case "June":
      case "July":
      case "August":
        return "Summer";
      case "September":
      case "October":
      case "November":
        return "Autumn";
      default:
        return "";
    }
  }

  // Helper: shuffle
  function shuffleArray(arr) {
    const a = arr.slice();
    for (let i = a.length - 1; i > 0; i--) {
      const j = Math.floor(Math.random() * (i + 1));
      [a[i], a[j]] = [a[j], a[i]];
    }
    return a;
  }

  // ==============================
  // SLIDE NAVIGATION
  // ==============================
  const slides = document.querySelectorAll(".slide");
  const prevBtn = document.getElementById("prevSlide");
  const nextBtn = document.getElementById("nextSlide");
  const slideIndicator = document.getElementById("slideIndicator");
  let currentSlide = 0;

  function updateSlides() {
    slides.forEach((s, i) => {
      s.classList.toggle("active", i === currentSlide);
    });
    slideIndicator.textContent = `Slide ${currentSlide + 1} of ${slides.length}`;
    prevBtn.classList.toggle("btn-disabled", currentSlide === 0);
    nextBtn.classList.toggle("btn-disabled", currentSlide === slides.length - 1);
  }

  prevBtn.addEventListener("click", () => {
    if (currentSlide > 0) {
      currentSlide--;
      updateSlides();
    }
  });

  nextBtn.addEventListener("click", () => {
    if (currentSlide < slides.length - 1) {
      currentSlide++;
      updateSlides();
    }
  });

  updateSlides();

  // ==============================
  // SLIDE 1 – Calendar Jump Puzzle (Difficulty B)
  // ==============================
  (function setupCalendarJump() {
    const puzzleTextEl = document.getElementById("calPuzzleText");
    const buttonsEl = document.getElementById("calDayButtons");
    const feedbackEl = document.getElementById("calFeedback");
    const newBtn = document.getElementById("calNew");

    let correctDay = null;

    // Generate puzzle: "The 1st of [Month] is a [Day]. What day is [N] [Month]?"
    function newPuzzle() {
      feedbackEl.textContent = "";
      feedbackEl.className = "feedback";

      const month = months[Math.floor(Math.random() * months.length)];
      const firstDay = days[Math.floor(Math.random() * days.length)];
      const monthLen = monthLengths[month];

      // pick a target date between 2 and monthLen (not 1)
      const targetDate = Math.floor(Math.random() * (monthLen - 1)) + 2;

      // compute correct day
      const firstIndex = days.indexOf(firstDay);
      const offset = (targetDate - 1) % 7;
      const correctIndex = (firstIndex + offset) % 7;
      correctDay = days[correctIndex];

      puzzleTextEl.innerHTML =
        `The <strong>1st of ${month}</strong> is a <strong>${firstDay}</strong>.<br>` +
        `What day of the week is the <strong>${targetDate}${getOrdinalSuffix(targetDate)} of ${month}</strong>?`;

      // create day buttons
      buttonsEl.innerHTML = "";
      days.forEach(d => {
        const btn = document.createElement("button");
        btn.className = "btn btn-ghost";
        btn.textContent = d;
        btn.addEventListener("click", () => {
          if (d === correctDay) {
            feedbackEl.textContent = `Correct! 🎉 It is ${correctDay}.`;
            feedbackEl.className = "feedback correct";
          } else {
            feedbackEl.textContent = `Not ${d}. Try again! 😅`;
            feedbackEl.className = "feedback incorrect";
          }
        });
        buttonsEl.appendChild(btn);
      });
    }

    function getOrdinalSuffix(n) {
      if (n % 100 >= 11 && n % 100 <= 13) return "th";
      switch (n % 10) {
        case 1: return "st";
        case 2: return "nd";
        case 3: return "rd";
        default: return "th";
      }
    }

    newBtn.addEventListener("click", newPuzzle);
    newPuzzle();
  })();

  // ==============================
  // SLIDE 2 – Time Travel: Day + Season (Difficulty C)
  // ==============================
  (function setupTimeTravel() {
    const textEl = document.getElementById("jumpText");
    const dayChoicesEl = document.getElementById("jumpDayChoices");
    const seasonChoicesEl = document.getElementById("jumpSeasonChoices");
    const feedbackEl = document.getElementById("jumpFeedback");
    const checkBtn = document.getElementById("jumpCheck");
    const newBtn = document.getElementById("jumpNew");

    let correctFutureDay = null;
    let correctFutureSeason = null;
    let chosenDay = null;
    let chosenSeason = null;

    function newPuzzle() {
      feedbackEl.textContent = "";
      feedbackEl.className = "feedback";

      chosenDay = null;
      chosenSeason = null;

      // random starting day, month, date, and step
      const startDay = days[Math.floor(Math.random() * days.length)];
      const startMonthIndex = Math.floor(Math.random() * months.length);
      const startMonth = months[startMonthIndex];
      const maxDate = monthLengths[startMonth];

      const startDate = Math.floor(Math.random() * maxDate) + 1; // 1..maxDate

      const step = Math.floor(Math.random() * 18) + 8; // 8..25 days

      // compute future
      const startDayIndex = days.indexOf(startDay);
      const futureDayIndex = (startDayIndex + step) % 7;
      correctFutureDay = days[futureDayIndex];

      // month/date travel
      let remaining = step;
      let currentMonthIndex = startMonthIndex;
      let currentDate = startDate;

      while (remaining > 0) {
        const currentMonthName = months[currentMonthIndex];
        const length = monthLengths[currentMonthName];
        const daysLeftThisMonth = length - currentDate;

        if (remaining <= daysLeftThisMonth) {
          currentDate += remaining;
          remaining = 0;
        } else {
          remaining -= (daysLeftThisMonth + 1);
          currentMonthIndex++;
          if (currentMonthIndex >= months.length) {
            currentMonthIndex = months.length - 1; // stay in December (no next year logic)
          }
          currentDate = 1;
        }
      }

      const futureMonthName = months[currentMonthIndex];
      correctFutureSeason = getSeasonForMonth(futureMonthName);

      textEl.innerHTML =
        `Today is <strong>${startDay}, ${startDate} ${startMonth}</strong>.<br>` +
        `In <strong>${step} days</strong>, what will be the <strong>day of the week</strong> and the <strong>season</strong>?`;

      // build day choices
      dayChoicesEl.innerHTML = "";
      days.forEach(d => {
        const btn = document.createElement("button");
        btn.className = "btn btn-ghost";
        btn.textContent = d;
        btn.addEventListener("click", () => {
          chosenDay = d;
          // highlight selected
          [...dayChoicesEl.children].forEach(b => b.classList.remove("btn-neon-primary"));
          btn.classList.add("btn-neon-primary");
        });
        dayChoicesEl.appendChild(btn);
      });

      // build season choices
      seasonChoicesEl.innerHTML = "";
      seasons.forEach(s => {
        const btn = document.createElement("button");
        btn.className = "btn btn-ghost";
        btn.textContent = s;
        btn.addEventListener("click", () => {
          chosenSeason = s;
          [...seasonChoicesEl.children].forEach(b => b.classList.remove("btn-neon-secondary"));
          btn.classList.add("btn-neon-secondary");
        });
        seasonChoicesEl.appendChild(btn);
      });
    }

    checkBtn.addEventListener("click", () => {
      if (!chosenDay || !chosenSeason) {
        feedbackEl.textContent = "Choose a day and a season first! 😉";
        feedbackEl.className = "feedback incorrect";
        return;
      }

      if (chosenDay === correctFutureDay && chosenSeason === correctFutureSeason) {
        feedbackEl.textContent = `Perfect! 🎉 The future day is ${correctFutureDay} and the season is ${correctFutureSeason}.`;
        feedbackEl.className = "feedback correct";
      } else if (chosenDay === correctFutureDay) {
        feedbackEl.textContent = `The day is correct (${correctFutureDay}) but the season is not. Try again for the season!`;
        feedbackEl.className = "feedback incorrect";
      } else if (chosenSeason === correctFutureSeason) {
        feedbackEl.textContent = `The season is correct (${correctFutureSeason}) but the day is not. Try again for the day!`;
        feedbackEl.className = "feedback incorrect";
      } else {
        feedbackEl.textContent = "Both the day and the season are wrong. Think again and try! 😅";
        feedbackEl.className = "feedback incorrect";
      }
    });

    newBtn.addEventListener("click", newPuzzle);
    newPuzzle();
  })();

  // ==============================
  // SLIDE 3 – Secret Rule Sequence (Difficulty C)
  // ==============================
  (function setupSequences() {
    const seqTextEl = document.getElementById("seqText");
    const seqHintEl = document.getElementById("seqHint");
    const seqOptionsEl = document.getElementById("seqOptions");
    const seqFeedbackEl = document.getElementById("seqFeedback");
    const seqCheckBtn = document.getElementById("seqCheck");
    const seqNewBtn = document.getElementById("seqNew");

    let currentPuzzle = null;
    let chosenAnswer = null;

    // Predefined tricky sequences
    const puzzles = [
      {
        sequence: ["Monday", "Wednesday", "Saturday", "Tuesday"],
        answer: "Friday",
        options: ["Thursday","Friday","Sunday","Monday"],
        hint: "Look at how many days you jump each time: +2, then +3, then +4..."
      },
      {
        sequence: ["January", "March", "April", "June"],
        answer: "July",
        options: ["May","July","August","September"],
        hint: "Think of month numbers and a pattern of +2, +1, +2..."
      },
      {
        sequence: ["Winter", "March", "Summer", "September"],
        answer: "Winter",
        options: ["Autumn","July","Winter","December"],
        hint: "Season → first month of next season → season → first month of next season → ?"
      },
      {
        sequence: ["Sunday", "Tuesday", "Friday"],
        answer: "Monday",
        options: ["Monday","Wednesday","Thursday","Saturday"],
        hint: "Jump +2 days, then +3, then +4..."
      },
      {
        sequence: ["April", "May", "July", "August"],
        answer: "October",
        options: ["September","October","November","December"],
        hint: "Short gap (1 month), long gap (2 months), short gap (1 month) ... what next?"
      },
      {
        sequence: ["Spring", "June", "Autumn"],
        answer: "December",
        options: ["December","February","Winter","August"],
        hint: "Season → middle month of next season → next season → ?"
      }
    ];

    function newSequence() {
      seqFeedbackEl.textContent = "";
      seqFeedbackEl.className = "feedback";
      chosenAnswer = null;

      currentPuzzle = puzzles[Math.floor(Math.random() * puzzles.length)];
      seqTextEl.textContent = currentPuzzle.sequence.join("  →  ");
      seqHintEl.textContent = currentPuzzle.hint;

      // render options
      seqOptionsEl.innerHTML = "";
      currentPuzzle.options.forEach(opt => {
        const btn = document.createElement("button");
        btn.className = "btn btn-ghost";
        btn.textContent = opt;
        btn.addEventListener("click", () => {
          chosenAnswer = opt;
          [...seqOptionsEl.children].forEach(b => b.classList.remove("btn-neon-primary"));
          btn.classList.add("btn-neon-primary");
        });
        seqOptionsEl.appendChild(btn);
      });
    }

    seqCheckBtn.addEventListener("click", () => {
      if (!chosenAnswer) {
        seqFeedbackEl.textContent = "Choose an answer first. 😉";
        seqFeedbackEl.className = "feedback incorrect";
        return;
      }
      if (chosenAnswer === currentPuzzle.answer) {
        seqFeedbackEl.textContent = `Correct! 🎉 The next element is ${currentPuzzle.answer}.`;
        seqFeedbackEl.className = "feedback correct";
      } else {
        seqFeedbackEl.textContent = `Not ${chosenAnswer}. Think about the rule and try again!`;
        seqFeedbackEl.className = "feedback incorrect";
      }
    });

    seqNewBtn.addEventListener("click", newSequence);
    newSequence();
  })();

  // ==============================
  // SLIDE 4 – Story Problem Lab (Difficulty C)
  // ==============================
  (function setupStoryProblems() {
    const storyTextEl = document.getElementById("storyText");
    const storyInput = document.getElementById("storyAnswer");
    const storyFeedbackEl = document.getElementById("storyFeedback");
    const storyCheckBtn = document.getElementById("storyCheck");
    const storyNewBtn = document.getElementById("storyNew");

    let currentProblem = null;

    // Each problem has a text and one or more acceptable answers (strings or numbers as strings)
    const problems = [
      {
        text:
          "Problem 1:\n" +
          "Today is Friday, 29 January. The next Monday is the first day of a new month.\n" +
          "Write the name of that month in English.",
        answers: ["february"]
      },
      {
        text:
          "Problem 2:\n" +
          "In the Northern Hemisphere, Winter has three months: December and two more.\n" +
          "Write ONE of the other Winter months in English.",
        answers: ["january","february"]
      },
      {
        text:
          "Problem 3:\n" +
          "A course starts on the third Thursday of September. Today is Thursday, 3 September.\n" +
          "How many days are there until the course starts?",
        answers: ["14"]
      },
      {
        text:
          "Problem 4:\n" +
          "Today is Sunday, 30 May. In 3 days Emma starts her summer English course.\n" +
          "Write the day of the week of her first lesson (in English).",
        answers: ["wednesday"]
      },
      {
        text:
          "Problem 5:\n" +
          "Marco loves Autumn. His birthday is on 5 October.\n" +
          "Write the season of his birthday (in English).",
        answers: ["autumn","fall"]
      },
      {
        text:
          "Problem 6:\n" +
          "You start a project on Monday, 28 February. You work on it for 5 days in a row.\n" +
          "On which day of the week do you finish? (Write the day in English.)",
        answers: ["friday"]
      }
    ];

    function newProblem() {
      storyFeedbackEl.textContent = "";
      storyFeedbackEl.className = "feedback";
      storyInput.value = "";

      currentProblem = problems[Math.floor(Math.random() * problems.length)];
      storyTextEl.textContent = currentProblem.text;
    }

    storyCheckBtn.addEventListener("click", () => {
      const val = storyInput.value.trim().toLowerCase();
      if (!val) {
        storyFeedbackEl.textContent = "Write an answer first. 🙂";
        storyFeedbackEl.className = "feedback incorrect";
        return;
      }
      if (currentProblem.answers.includes(val)) {
        storyFeedbackEl.textContent = "Correct! 🎉 Well done.";
        storyFeedbackEl.className = "feedback correct";
      } else {
        storyFeedbackEl.textContent = "That is not the expected answer. Think again and try once more! 😅";
        storyFeedbackEl.className = "feedback incorrect";
      }
    });

    storyNewBtn.addEventListener("click", newProblem);
    newProblem();
  })();
</script>

</body>
</html>
