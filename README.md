<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>American Music & Landmark Trivia</title>
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <style>
    body {
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      margin: 0;
      padding: 0;
      background: #0b1725;
      color: #f5f5f5;
    }
    .container {
      max-width: 800px;
      margin: 0 auto;
      padding: 1.5rem;
    }
    h1, h2 {
      text-align: center;
    }
    .card {
      background: #14253b;
      border-radius: 12px;
      padding: 1.25rem 1.5rem;
      box-shadow: 0 4px 12px rgba(0,0,0,0.4);
      margin-top: 1rem;
    }
    .question-text {
      font-size: 1.15rem;
      margin-bottom: 1rem;
    }
    .answers {
      display: flex;
      flex-direction: column;
      gap: 0.5rem;
    }
    button.answer-btn {
      text-align: left;
      border: 1px solid #31456b;
      background: #1b2b45;
      color: #f5f5f5;
      padding: 0.6rem 0.75rem;
      border-radius: 8px;
      font-size: 0.98rem;
      cursor: pointer;
      transition: background 0.15s, transform 0.05s, border-color 0.15s;
    }
    button.answer-btn:hover {
      background: #23365a;
      border-color: #4d6dff;
    }
    button.answer-btn.selected {
      background: #31456b;
      border-color: #6e8bff;
    }
    .controls {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-top: 1.25rem;
      gap: 0.5rem;
      flex-wrap: wrap;
    }
    .controls button {
      border-radius: 999px;
      border: none;
      padding: 0.6rem 1.1rem;
      font-size: 0.95rem;
      cursor: pointer;
      background: #4d6dff;
      color: #fff;
      box-shadow: 0 3px 8px rgba(0,0,0,0.3);
    }
    .controls button[disabled] {
      opacity: 0.4;
      cursor: default;
      box-shadow: none;
    }
    .pill {
      background: #1b2b45;
      border-radius: 999px;
      padding: 0.35rem 0.9rem;
      font-size: 0.85rem;
      border: 1px solid #31456b;
    }
    .score {
      font-weight: 600;
    }
    .hidden {
      display: none;
    }
    .result-list {
      margin-top: 1rem;
      font-size: 0.95rem;
    }
    .result-item {
      margin-bottom: 0.6rem;
      padding-bottom: 0.4rem;
      border-bottom: 1px dashed rgba(255,255,255,0.1);
    }
    .correct {
      color: #5af58c;
    }
    .incorrect {
      color: #ff8c8c;
    }
    .tag {
      font-size: 0.8rem;
      text-transform: uppercase;
      letter-spacing: 0.06em;
      background: #23365a;
      border-radius: 999px;
      padding: 0.2rem 0.7rem;
      display: inline-block;
      margin-bottom: 0.3rem;
      color: #c9d4ff;
    }
    @media (max-width: 600px) {
      .controls {
        flex-direction: column;
        align-items: stretch;
      }
      .controls button {
        width: 100%;
        text-align: center;
      }
    }
  </style>
</head>
<body>
  <div class="container">
    <h1>American Music & Landmark Trivia</h1>
    <p style="text-align:center; margin-bottom:0.5rem;">
      Read the question, tap your answer, then go to the next one. See your score at the end!
    </p>
    <p style="text-align:center; font-size:0.9rem; opacity:0.8;">
      Keep your own score if you want, relax, and have fun.
    </p>

    <div id="quiz-card" class="card">
      <div id="category-tag" class="tag">Landmarks</div>
      <div id="question-counter" class="pill" style="margin-bottom:0.75rem;">Question 1 of 40</div>
      <div id="question-text" class="question-text"></div>
      <div id="answers" class="answers"></div>

      <div class="controls">
        <button id="prev-btn">Previous</button>
        <span class="pill">
          Score: <span id="score-current">0</span>
        </span>
        <button id="next-btn">Next</button>
      </div>
    </div>

    <div id="result-card" class="card hidden">
      <h2>Your Results</h2>
      <p class="score">
        You scored <span id="score-final"></span> out of <span id="total-questions"></span>.
      </p>
      <p style="font-size:0.9rem; opacity:0.85; margin-bottom:0.5rem;">
        Scroll to see which ones you got right and the correct answers.
      </p>
      <div id="result-list" class="result-list"></div>
      <div style="margin-top:1rem; text-align:center;">
        <button id="restart-btn">Play Again</button>
      </div>
    </div>
  </div>

  <script>
    // Quiz data from your PowerPoint (landmarks + music)
    const questions = [
      // LANDMARKS
      {
        category: "Landmarks",
        text: "Which city is home to the Golden Gate Bridge?",
        options: ["Los Angeles", "San Francisco", "Seattle", "Chicago"],
        correctIndex: 1
      },
      {
        category: "Landmarks",
        text: "Which monument features four U.S. presidents carved into a mountain?",
        options: ["Mount Rushmore", "The Alamo", "Gateway Arch", "Liberty Bell"],
        correctIndex: 0
      },
      {
        category: "Landmarks",
        text: "Which country gave the Statue of Liberty to the United States?",
        options: ["Spain", "France", "Italy", "Canada"],
        correctIndex: 1
      },
      {
        category: "Landmarks",
        text: "In which city is the White House located?",
        options: ["New York City", "Washington, D.C.", "Boston", "Philadelphia"],
        correctIndex: 1
      },
      {
        category: "Landmarks",
        text: "Which landmark is a giant arch in St. Louis?",
        options: ["Gateway Arch", "Space Needle", "Willis Tower", "Hollywood Sign"],
        correctIndex: 0
      },
      {
        category: "Landmarks",
        text: "Which landmark is located in New York Harbor?",
        options: ["Statue of Liberty", "Mount Rushmore", "The Alamo", "Grand Canyon"],
        correctIndex: 0
      },
      {
        category: "Landmarks",
        text: "Which famous sign is found in Los Angeles?",
        options: ["Hollywood Sign", "Lincoln Memorial", "Golden Gate Bridge", "Liberty Bell"],
        correctIndex: 0
      },
      {
        category: "Landmarks",
        text: "Which U.S. landmark is known for its massive canyon in Arizona?",
        options: ["Grand Canyon", "Yosemite Falls", "Niagara Falls", "Bryce Canyon"],
        correctIndex: 0
      },
      {
        category: "Landmarks",
        text: "Which landmark is in Seattle?",
        options: ["Space Needle", "Gateway Arch", "Mount Rushmore", "Alcatraz"],
        correctIndex: 0
      },
      {
        category: "Landmarks",
        text: "Which famous prison island is in San Francisco Bay?",
        options: ["Alcatraz Island", "Ellis Island", "Catalina Island", "Key West"],
        correctIndex: 0
      },
      {
        category: "Landmarks",
        text: "Which landmark is in Philadelphia and tied to American independence?",
        options: ["Independence Hall", "The Alamo", "Mount Vernon", "Graceland"],
        correctIndex: 0
      },
      {
        category: "Landmarks",
        text: "Which building is the official home of the U.S. president?",
        options: ["The White House", "Capitol Hill", "Pentagon", "Supreme Court"],
        correctIndex: 0
      },
      {
        category: "Landmarks",
        text: "Which landmark is famous for its suspension bridge and orange color?",
        options: ["Golden Gate Bridge", "Brooklyn Bridge", "George Washington Bridge", "Mackinac Bridge"],
        correctIndex: 0
      },
      {
        category: "Landmarks",
        text: "Which site is in South Dakota?",
        options: ["Mount Rushmore", "Statue of Liberty", "Space Needle", "Hollywood Sign"],
        correctIndex: 0
      },
      {
        category: "Landmarks",
        text: "Which landmark is a symbol of freedom in New York Harbor?",
        options: ["Statue of Liberty", "Gateway Arch", "Lincoln Memorial", "Alamo"],
        correctIndex: 0
      },
      {
        category: "Landmarks",
        text: "Which famous landmark is in Nashville, Tennessee?",
        options: ["Parthenon", "Space Needle", "Mount Rushmore", "Gateway Arch"],
        correctIndex: 0
      },
      {
        category: "Landmarks",
        text: "Which historic site is in San Antonio, Texas?",
        options: ["The Alamo", "The White House", "Yosemite", "The Capitol"],
        correctIndex: 0
      },
      {
        category: "Landmarks",
        text: "Which famous bridge connects San Francisco and Marin County?",
        options: ["Golden Gate Bridge", "Brooklyn Bridge", "Sunshine Skyway Bridge", "Chesapeake Bay Bridge"],
        correctIndex: 0
      },
      {
        category: "Landmarks",
        text: "Which famous building in New York City has 102 floors and a famous observatory deck?",
        options: ["Empire State Building", "Sears Tower", "One World Trade Center", "Chrysler Building"],
        correctIndex: 0
      },
      {
        category: "Landmarks",
        text: "Which landmark is a huge man-made dam on the border of Nevada and Arizona?",
        options: ["Hoover Dam", "Glen Canyon Dam", "Aswan Dam", "Boulder Dam"],
        correctIndex: 0
      },
      {
        category: "Landmarks",
        text: "Which natural wonder is a massive waterfall on the U.S.–Canada border?",
        options: ["Niagara Falls", "Victoria Falls", "Angel Falls", "Iguazu Falls"],
        correctIndex: 0
      },
      {
        category: "Landmarks",
        text: "Which national park is famous for its geysers like Old Faithful?",
        options: ["Yellowstone National Park", "Grand Canyon National Park", "Zion National Park", "Everglades National Park"],
        correctIndex: 0
      },
      {
        category: "Landmarks",
        text: "Which California park is known for El Capitan and giant sequoia trees?",
        options: ["Yosemite National Park", "Rocky Mountain National Park", "Acadia National Park", "Glacier National Park"],
        correctIndex: 0
      },
      {
        category: "Landmarks",
        text: "Which shiny sculpture in Chicago is nicknamed 'The Bean'?",
        options: ["Cloud Gate", "Gateway Arch", "Liberty Bell", "Bean Tower"],
        correctIndex: 0
      },

      // MUSIC
      {
        category: "Music",
        text: "Who is known as the King of Rock and Roll?",
        options: ["Elvis Presley", "Frank Sinatra", "Johnny Cash", "Bob Dylan"],
        correctIndex: 0
      },
      {
        category: "Music",
        text: "Which band had John, Paul, George, and Ringo?",
        options: ["The Beatles", "The Rolling Stones", "The Eagles", "The Beach Boys"],
        correctIndex: 0
      },
      {
        category: "Music",
        text: "What city were The Beatles from?",
        options: ["London", "Liverpool", "Manchester", "Bristol"],
        correctIndex: 1
      },
      {
        category: "Music",
        text: "Who sang 'What a Wonderful World'?",
        options: ["Louis Armstrong", "Ray Charles", "Stevie Wonder", "Nat King Cole"],
        correctIndex: 0
      },
      {
        category: "Music",
        text: "Who is known as the 'Man in Black' in country music?",
        options: ["Johnny Cash", "Kenny Rogers", "Willie Nelson", "Garth Brooks"],
        correctIndex: 0
      },
      {
        category: "Music",
        text: "Which singer is famous for the song 'Like a Rolling Stone'?",
        options: ["Bob Dylan", "Elvis Presley", "Prince", "Willie Nelson"],
        correctIndex: 0
      },
      {
        category: "Music",
        text: "Who sang the hit song 'Respect'?",
        options: ["Aretha Franklin", "Tina Turner", "Whitney Houston", "Diana Ross"],
        correctIndex: 0
      },
      {
        category: "Music",
        text: "Who is widely known as the Queen of Pop?",
        options: ["Madonna", "Cher", "Dolly Parton", "Barbra Streisand"],
        correctIndex: 0
      },
      {
        category: "Music",
        text: "Who sang the famous 1990s version of 'I Will Always Love You'?",
        options: ["Whitney Houston", "Celine Dion", "Mariah Carey", "Adele"],
        correctIndex: 0
      },
      {
        category: "Music",
        text: "Which singer is known for the rock and roll hit 'Jailhouse Rock'?",
        options: ["Elvis Presley", "Chuck Berry", "Bruce Springsteen", "Neil Diamond"],
        correctIndex: 0
      },
      {
        category: "Music",
        text: "Which band sang the classic song 'Hotel California'?",
        options: ["The Eagles", "The Doors", "Journey", "Fleetwood Mac"],
        correctIndex: 0
      },
      {
        category: "Music",
        text: "Which artist released the album and song 'Born in the U.S.A.'?",
        options: ["Bruce Springsteen", "Tom Petty", "Billy Joel", "Neil Young"],
        correctIndex: 0
      },
      {
        category: "Music",
        text: "Which singer is famous for the song 'Purple Rain'?",
        options: ["Prince", "Michael Jackson", "Usher", "Stevie Wonder"],
        correctIndex: 0
      },
      {
        category: "Music",
        text: "Which group sang the catchy song 'ABC'?",
        options: ["The Jackson 5", "The Commodores", "Boyz II Men", "Earth, Wind & Fire"],
        correctIndex: 0
      },
      {
        category: "Music",
        text: "Who is known as 'The Boss' and sang 'Born to Run'?",
        options: ["Bruce Springsteen", "Bob Seger", "Tom Petty", "John Mellencamp"],
        correctIndex: 0
      },
      {
        category: "Music",
        text: "Which country singer is famous for the song 'Friends in Low Places'?",
        options: ["Garth Brooks", "Tim McGraw", "Alan Jackson", "Toby Keith"],
        correctIndex: 0
      },
      {
        category: "Music",
        text: "Which singer-songwriter performed the hit song 'American Pie'?",
        options: ["Don McLean", "James Taylor", "Bob Seger", "John Denver"],
        correctIndex: 0
      },
      {
        category: "Music",
        text: "Which singer is famous for leading the song 'Sweet Caroline' at sporting events?",
        options: ["Neil Diamond", "Paul Simon", "Billy Joel", "Barry Manilow"],
        correctIndex: 0
      },
      {
        category: "Music",
        text: "Which singer is famous for the song 'Jolene'?",
        options: ["Dolly Parton", "Shania Twain", "Reba McEntire", "Faith Hill"],
        correctIndex: 0
      }
    ];

    let currentIndex = 0;
    let selections = new Array(questions.length).fill(null);

    const categoryTag = document.getElementById("category-tag");
    const questionCounter = document.getElementById("question-counter");
    const questionText = document.getElementById("question-text");
    const answersContainer = document.getElementById("answers");
    const prevBtn = document.getElementById("prev-btn");
    const nextBtn = document.getElementById("next-btn");
    const scoreCurrent = document.getElementById("score-current");

    const quizCard = document.getElementById("quiz-card");
    const resultCard = document.getElementById("result-card");
    const scoreFinal = document.getElementById("score-final");
    const totalQuestions = document.getElementById("total-questions");
    const resultList = document.getElementById("result-list");
    const restartBtn = document.getElementById("restart-btn");

    function computeScore() {
      let score = 0;
      selections.forEach((sel, idx) => {
        if (sel === questions[idx].correctIndex) score++;
      });
      return score;
    }

    function renderQuestion() {
      const q = questions[currentIndex];
      categoryTag.textContent = q.category;
      questionCounter.textContent = `Question ${currentIndex + 1} of ${questions.length}`;
      questionText.textContent = q.text;
      answersContainer.innerHTML = "";

      q.options.forEach((opt, idx) => {
        const btn = document.createElement("button");
        btn.className = "answer-btn";
        btn.textContent = String.fromCharCode(65 + idx) + ". " + opt;
        if (selections[currentIndex] === idx) {
          btn.classList.add("selected");
        }
        btn.addEventListener("click", () => {
          selections[currentIndex] = idx;
          renderQuestion(); // re-render to update selection visuals
          scoreCurrent.textContent = computeScore();
        });
        answersContainer.appendChild(btn);
      });

      prevBtn.disabled = currentIndex === 0;
      nextBtn.textContent = currentIndex === questions.length - 1 ? "Finish" : "Next";
    }

    function showResults() {
      quizCard.classList.add("hidden");
      resultCard.classList.remove("hidden");
      const score = computeScore();
      scoreFinal.textContent = score;
      totalQuestions.textContent = questions.length;

      resultList.innerHTML = "";
      questions.forEach((q, idx) => {
        const div = document.createElement("div");
        div.className = "result-item";
        const userSel = selections[idx];

        const gotItRight = userSel === q.correctIndex;
        const statusClass = gotItRight ? "correct" : "incorrect";
        const statusText = gotItRight ? "Correct" : "Incorrect";

        const correctLabel = String.fromCharCode(65 + q.correctIndex) + ". " + q.options[q.correctIndex];
        let userLabel = userSel === null
          ? "No answer"
          : String.fromCharCode(65 + userSel) + ". " + q.options[userSel];

        div.innerHTML = `
          <div><strong>${idx + 1}. ${q.text}</strong></div>
          <div class="${statusClass}">${statusText}</div>
          <div>Correct answer: ${correctLabel}</div>
          <div>Your answer: ${userLabel}</div>
        `;
        resultList.appendChild(div);
      });
    }

    prevBtn.addEventListener("click", () => {
      if (currentIndex > 0) {
        currentIndex--;
        renderQuestion();
      }
    });

    nextBtn.addEventListener("click", () => {
      if (currentIndex < questions.length - 1) {
        currentIndex++;
        renderQuestion();
      } else {
        showResults();
      }
    });

    restartBtn.addEventListener("click", () => {
      selections = new Array(questions.length).fill(null);
      currentIndex = 0;
      scoreCurrent.textContent = "0";
      resultCard.classList.add("hidden");
      quizCard.classList.remove("hidden");
      renderQuestion();
    });

    // initial render
    renderQuestion();
  </script>
</body>
</html>
