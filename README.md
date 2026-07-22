
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>The Med Student's Kitchen — UTN Nutrition Rx</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,400;9..144,600;9..144,700&family=IBM+Plex+Mono:wght@400;500;600&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
  :root{
    --paper:#fbfaf7;
    --chart-line:#dcd9d0;
    --navy:#132743;
    --navy-soft:#2c4265;
    --clinical-red:#a6394a;
    --health-green:#3e6b52;
    --health-green-soft:#e4ede7;
    --amber:#b4802f;
    --ink:#1c1c1a;
  }

  *{box-sizing:border-box;}
  html{scroll-behavior:smooth;}
  body{
    margin:0;
    background:var(--paper);
    background-image:
      repeating-linear-gradient(to bottom, transparent, transparent 38px, var(--chart-line) 39px);
    color:var(--ink);
    font-family:'Inter', sans-serif;
    line-height:1.5;
  }

  a{color:inherit;}

  /* ---------- HERO ---------- */
  .hero{
    max-width:1040px;
    margin:0 auto;
    padding:64px 24px 32px;
    border-bottom:2px solid var(--navy);
  }
  .hero-eyebrow{
    font-family:'IBM Plex Mono', monospace;
    font-size:12px;
    letter-spacing:0.14em;
    text-transform:uppercase;
    color:var(--clinical-red);
    display:flex;
    align-items:center;
    gap:10px;
  }
  .hero-eyebrow::before{
    content:"";
    width:9px;height:9px;border-radius:50%;
    background:var(--clinical-red);
    box-shadow:0 0 0 3px rgba(166,57,74,0.15);
  }
  h1.hero-title{
    font-family:'Fraunces', serif;
    font-weight:600;
    font-size:clamp(2.4rem, 5vw, 4rem);
    line-height:1.02;
    margin:14px 0 6px;
    color:var(--navy);
  }
  .hero-sub{
    font-size:1.05rem;
    max-width:640px;
    color:var(--navy-soft);
    margin-bottom:28px;
  }
  .hero-meta{
    font-family:'IBM Plex Mono', monospace;
    font-size:12.5px;
    color:#6b6b63;
    display:flex;
    gap:28px;
    flex-wrap:wrap;
    border-top:1px dashed var(--chart-line);
    padding-top:14px;
  }
  .hero-meta strong{color:var(--ink);}

  /* ---------- Rx SYSTEM EXPLAINER ---------- */
  .rx-explainer{
    max-width:1040px;
    margin:0 auto;
    padding:36px 24px;
    display:grid;
    grid-template-columns:1.1fr 1fr;
    gap:32px;
    border-bottom:2px solid var(--navy);
  }
  @media (max-width:760px){ .rx-explainer{grid-template-columns:1fr;} }

  .rx-explainer h2{
    font-family:'Fraunces', serif;
    font-size:1.5rem;
    color:var(--navy);
    margin:0 0 10px;
  }
  .rx-explainer p{margin:0 0 12px; color:#3a3a35; font-size:0.96rem;}

  .rx-formula{
    font-family:'IBM Plex Mono', monospace;
    background:var(--navy);
    color:#f2ede2;
    padding:16px 18px;
    border-radius:4px;
    font-size:13.5px;
    line-height:1.7;
  }
  .rx-formula .op{color:#e0a45c;}
  .rx-formula .lbl{color:#8fb8a3;}

  .rx-scale{
    display:flex;
    flex-direction:column;
    gap:8px;
    font-family:'IBM Plex Mono', monospace;
    font-size:12.5px;
  }
  .rx-scale-row{
    display:flex;
    align-items:center;
    gap:10px;
    padding:8px 10px;
    background:#fff;
    border:1px solid var(--chart-line);
    border-radius:3px;
  }
  .rx-dot{width:10px;height:10px;border-radius:50%;flex-shrink:0;}

  /* ---------- FILTERS ---------- */
  .filters{
    max-width:1040px;
    margin:0 auto;
    padding:22px 24px 0;
    display:flex;
    gap:10px;
    flex-wrap:wrap;
  }
  .filter-btn{
    font-family:'IBM Plex Mono', monospace;
    font-size:12px;
    letter-spacing:0.04em;
    text-transform:uppercase;
    background:#fff;
    border:1px solid var(--navy);
    color:var(--navy);
    padding:8px 14px;
    border-radius:2px;
    cursor:pointer;
    transition:background .15s, color .15s;
  }
  .filter-btn:hover{background:#eef1f5;}
  .filter-btn.active{background:var(--navy); color:#fff;}

  /* ---------- RECIPE GRID ---------- */
  .grid{
    max-width:1040px;
    margin:0 auto;
    padding:28px 24px 80px;
    display:grid;
    grid-template-columns:repeat(auto-fit, minmax(310px, 1fr));
    gap:22px;
  }

  .chart{
    background:#fff;
    border:1px solid var(--chart-line);
    border-top:3px solid var(--navy);
    border-radius:2px;
    padding:20px 20px 18px;
    position:relative;
    transition:transform .18s ease, box-shadow .18s ease;
  }
  .chart:hover{
    transform:translateY(-3px);
    box-shadow:0 10px 24px rgba(19,39,67,0.10);
  }

  .chart-top{
    display:flex;
    justify-content:space-between;
    align-items:flex-start;
    gap:10px;
    margin-bottom:10px;
  }
  .chart-id{
    font-family:'IBM Plex Mono', monospace;
    font-size:11px;
    color:#9a978c;
    letter-spacing:0.06em;
  }
  .chart-title{
    font-family:'Fraunces', serif;
    font-size:1.28rem;
    font-weight:600;
    color:var(--navy);
    margin:2px 0 4px;
  }
  .chart-desc{
    font-size:0.9rem;
    color:#4a4a44;
    margin:0 0 14px;
  }

  .rx-badge{
    flex-shrink:0;
    width:58px;height:58px;
    border-radius:50%;
    border:2px solid var(--navy);
    display:flex;
    flex-direction:column;
    align-items:center;
    justify-content:center;
    font-family:'IBM Plex Mono', monospace;
  }
  .rx-badge .num{font-size:1.15rem; font-weight:600; line-height:1;}
  .rx-badge .den{font-size:9px; color:#9a978c;}

  .vitals{
    display:flex;
    gap:18px;
    margin-bottom:14px;
    font-family:'IBM Plex Mono', monospace;
    font-size:11px;
  }
  .vital-row{flex:1;}
  .vital-label{
    text-transform:uppercase;
    letter-spacing:0.06em;
    color:#8c897e;
    margin-bottom:5px;
    display:block;
  }
  .bars{display:flex; gap:3px;}
  .bar{
    height:7px; flex:1;
    background:#e7e4da;
    border-radius:1px;
  }
  .bar.on-diff{background:var(--amber);}
  .bar.on-health{background:var(--health-green);}

  .chart-facts{
    display:flex;
    gap:14px;
    font-family:'IBM Plex Mono', monospace;
    font-size:11px;
    color:#6b6b63;
    border-top:1px dashed var(--chart-line);
    padding-top:10px;
    margin-bottom:12px;
  }

  .toggle-btn{
    background:none;
    border:1px solid var(--navy);
    color:var(--navy);
    font-family:'Inter', sans-serif;
    font-size:12.5px;
    font-weight:600;
    padding:7px 12px;
    border-radius:2px;
    cursor:pointer;
    width:100%;
  }
  .toggle-btn:hover{background:var(--navy); color:#fff;}

  .chart-details{
    display:none;
    margin-top:14px;
    border-top:1px solid var(--chart-line);
    padding-top:14px;
  }
  .chart-details.open{display:block;}
  .chart-details h4{
    font-family:'IBM Plex Mono', monospace;
    font-size:11px;
    text-transform:uppercase;
    letter-spacing:0.06em;
    color:var(--clinical-red);
    margin:0 0 6px;
  }
  .chart-details ul, .chart-details ol{
    margin:0 0 14px;
    padding-left:18px;
    font-size:0.87rem;
    color:#3a3a35;
  }
  .chart-details li{margin-bottom:4px;}
  .why{
    background:var(--health-green-soft);
    border-left:3px solid var(--health-green);
    padding:9px 12px;
    font-size:0.82rem;
    color:#2c4a3a;
    border-radius:0 2px 2px 0;
  }

  .category-tag{
    display:inline-block;
    font-family:'IBM Plex Mono', monospace;
    font-size:10.5px;
    text-transform:uppercase;
    letter-spacing:0.05em;
    padding:3px 8px;
    border-radius:2px;
    margin-bottom:10px;
  }
  .tag-quick{background:#eef1f5; color:var(--navy-soft);}
  .tag-standard{background:#fbeee0; color:var(--amber);}
  .tag-intensive{background:#f3e1e3; color:var(--clinical-red);}

  footer{
    max-width:1040px;
    margin:0 auto;
    padding:24px;
    font-family:'IBM Plex Mono', monospace;
    font-size:11.5px;
    color:#9a978c;
    border-top:2px solid var(--navy);
    text-align:center;
  }
</style>
</head>
<body>

<div class="hero">
  <div class="hero-eyebrow">Nutrition Chart — Faculty of Health Sciences, UTN</div>
  <h1 class="hero-title">The Med Student's Kitchen</h1>
  <p class="hero-sub">Six recipes triaged for the schedule of a Universidad Técnica del Norte medicine student: clinical rotations, 6 a.m. anatomy, and a kitchen you visit maybe twice a week. Each one carries an Rx Score — the harder you work for it, and the better it is for you, the higher it scores.</p>
  <div class="hero-meta">
    <span><strong>6</strong> recipes on file</span>
    <span><strong>Rx 4–10</strong> score range</span>
    <span>Filed for: pre-clinical &amp; clinical years</span>
  </div>
</div>

<div class="rx-explainer">
  <div>
    <h2>How the Rx Score works</h2>
    <p>This isn't a difficulty rating in disguise, and it isn't a health rating in disguise — it's both, added together on purpose. A five-minute bowl of oats can be good for you, but it won't score like a dish that also asks something of your knife skills and your patience.</p>
    <p>Score low on a day you're post-call. Score high on a Sunday when you've got real time and want to actually cook.</p>
    <div class="rx-formula">
      <span class="lbl">PREP_DIFFICULTY</span> <span class="op">(1–5)</span> + <span class="lbl">NUTRITION_VALUE</span> <span class="op">(1–5)</span> <span class="op">=</span> <strong>RX_SCORE</strong> <span class="op">/10</span>
    </div>
  </div>
  <div class="rx-scale">
    <div class="rx-scale-row"><span class="rx-dot" style="background:var(--navy-soft)"></span> 4–5 · QUICK RELIEF — between classes, minimal cleanup</div>
    <div class="rx-scale-row"><span class="rx-dot" style="background:var(--amber)"></span> 6–8 · STANDARD TREATMENT — a real meal, moderate technique</div>
    <div class="rx-scale-row"><span class="rx-dot" style="background:var(--clinical-red)"></span> 9–10 · INTENSIVE CARE — a full session, worth the effort</div>
  </div>
</div>

<div class="filters" id="filters">
  <button class="filter-btn active" data-filter="all">All charts</button>
  <button class="filter-btn" data-filter="quick">Quick Relief (4–5)</button>
  <button class="filter-btn" data-filter="standard">Standard Treatment (6–8)</button>
  <button class="filter-btn" data-filter="intensive">Intensive Care (9–10)</button>
</div>

<div class="grid" id="grid">

  <!-- RECIPE 1 -->
  <div class="chart" data-category="quick" data-score="4">
    <div class="chart-top">
      <div>
        <div class="chart-id">CHART NO. 01</div>
        <div class="chart-title">Avocado Toast Rx</div>
      </div>
      <div class="rx-badge"><span class="num">4</span><span class="den">/10</span></div>
    </div>
    <span class="category-tag tag-quick">Quick Relief</span>
    <p class="chart-desc">The between-lectures standard. Mashed avocado, lime, chili flakes, on toasted whole grain bread.</p>
    <div class="vitals">
      <div class="vital-row">
        <span class="vital-label">Difficulty · 1/5</span>
        <div class="bars"><div class="bar on-diff"></div><div class="bar"></div><div class="bar"></div><div class="bar"></div><div class="bar"></div></div>
      </div>
      <div class="vital-row">
        <span class="vital-label">Health · 3/5</span>
        <div class="bars"><div class="bar on-health"></div><div class="bar on-health"></div><div class="bar on-health"></div><div class="bar"></div><div class="bar"></div></div>
      </div>
    </div>
    <div class="chart-facts"><span>⏱ 5 min</span><span>🍽 1 serving</span></div>
    <button class="toggle-btn">View ingredients &amp; steps</button>
    <div class="chart-details">
      <h4>Ingredients</h4>
      <ul>
        <li>1 ripe avocado</li>
        <li>2 slices whole grain bread</li>
        <li>1/2 lime, juiced</li>
        <li>Chili flakes, salt, pepper</li>
        <li>Optional: 1 boiled egg, sliced</li>
      </ul>
      <h4>Steps</h4>
      <ol>
        <li>Toast the bread.</li>
        <li>Mash avocado with lime juice, salt, and pepper.</li>
        <li>Spread over toast, top with chili flakes and egg if using.</li>
      </ol>
      <div class="why">Why this score: almost no technique involved, so difficulty stays low — but healthy fats and fiber keep the health score respectable.</div>
    </div>
  </div>

  <!-- RECIPE 2 -->
  <div class="chart" data-category="quick" data-score="5">
    <div class="chart-top">
      <div>
        <div class="chart-id">CHART NO. 02</div>
        <div class="chart-title">5-Minute Oatmeal Power Bowl</div>
      </div>
      <div class="rx-badge"><span class="num">5</span><span class="den">/10</span></div>
    </div>
    <span class="category-tag tag-quick">Quick Relief</span>
    <p class="chart-desc">Rolled oats, banana, peanut butter, cinnamon — built to survive a 7 a.m. clinical shift.</p>
    <div class="vitals">
      <div class="vital-row">
        <span class="vital-label">Difficulty · 1/5</span>
        <div class="bars"><div class="bar on-diff"></div><div class="bar"></div><div class="bar"></div><div class="bar"></div><div class="bar"></div></div>
      </div>
      <div class="vital-row">
        <span class="vital-label">Health · 4/5</span>
        <div class="bars"><div class="bar on-health"></div><div class="bar on-health"></div><div class="bar on-health"></div><div class="bar on-health"></div><div class="bar"></div></div>
      </div>
    </div>
    <div class="chart-facts"><span>⏱ 5 min</span><span>🍽 1 serving</span></div>
    <button class="toggle-btn">View ingredients &amp; steps</button>
    <div class="chart-details">
      <h4>Ingredients</h4>
      <ul>
        <li>1/2 cup rolled oats</li>
        <li>1 cup milk or plant milk</li>
        <li>1 banana, sliced</li>
        <li>1 tbsp peanut butter</li>
        <li>Cinnamon to taste</li>
      </ul>
      <h4>Steps</h4>
      <ol>
        <li>Microwave oats and milk for 2 minutes, stirring halfway.</li>
        <li>Top with banana, peanut butter, and cinnamon.</li>
      </ol>
      <div class="why">Why this score: still a one-bowl, no-knife-skills job, but whole grains, potassium, and protein push the health score up a point over the toast.</div>
    </div>
  </div>

  <!-- RECIPE 3 -->
  <div class="chart" data-category="standard" data-score="6">
    <div class="chart-top">
      <div>
        <div class="chart-id">CHART NO. 03</div>
        <div class="chart-title">Overnight Chia Pudding</div>
      </div>
      <div class="rx-badge"><span class="num">6</span><span class="den">/10</span></div>
    </div>
    <span class="category-tag tag-standard">Standard Treatment</span>
    <p class="chart-desc">Prepped the night before an early rotation, ready the moment your alarm goes off.</p>
    <div class="vitals">
      <div class="vital-row">
        <span class="vital-label">Difficulty · 2/5</span>
        <div class="bars"><div class="bar on-diff"></div><div class="bar on-diff"></div><div class="bar"></div><div class="bar"></div><div class="bar"></div></div>
      </div>
      <div class="vital-row">
        <span class="vital-label">Health · 4/5</span>
        <div class="bars"><div class="bar on-health"></div><div class="bar on-health"></div><div class="bar on-health"></div><div class="bar on-health"></div><div class="bar"></div></div>
      </div>
    </div>
    <div class="chart-facts"><span>⏱ 5 min + overnight</span><span>🍽 2 servings</span></div>
    <button class="toggle-btn">View ingredients &amp; steps</button>
    <div class="chart-details">
      <h4>Ingredients</h4>
      <ul>
        <li>4 tbsp chia seeds</li>
        <li>1 1/2 cups milk or plant milk</li>
        <li>1 tbsp honey or maple syrup</li>
        <li>1/2 tsp vanilla extract</li>
        <li>Berries and nuts, to top</li>
      </ul>
      <h4>Steps</h4>
      <ol>
        <li>Whisk chia seeds, milk, honey, and vanilla in a jar.</li>
        <li>Refrigerate at least 4 hours, ideally overnight, stirring once after 30 minutes to stop clumping.</li>
        <li>Top with berries and nuts before eating.</li>
      </ol>
      <div class="why">Why this score: the timing requires planning ahead, which is its own kind of difficulty, and the omega-3s and fiber in chia earn it a strong health mark.</div>
    </div>
  </div>

  <!-- RECIPE 4 -->
  <div class="chart" data-category="standard" data-score="8">
    <div class="chart-top">
      <div>
        <div class="chart-id">CHART NO. 04</div>
        <div class="chart-title">Quinoa &amp; Black Bean Power Bowl</div>
      </div>
      <div class="rx-badge"><span class="num">8</span><span class="den">/10</span></div>
    </div>
    <span class="category-tag tag-standard">Standard Treatment</span>
    <p class="chart-desc">A complete-protein bowl that reheats well — cook once, eat for three days between labs.</p>
    <div class="vitals">
      <div class="vital-row">
        <span class="vital-label">Difficulty · 3/5</span>
        <div class="bars"><div class="bar on-diff"></div><div class="bar on-diff"></div><div class="bar on-diff"></div><div class="bar"></div><div class="bar"></div></div>
      </div>
      <div class="vital-row">
        <span class="vital-label">Health · 5/5</span>
        <div class="bars"><div class="bar on-health"></div><div class="bar on-health"></div><div class="bar on-health"></div><div class="bar on-health"></div><div class="bar on-health"></div></div>
      </div>
    </div>
    <div class="chart-facts"><span>⏱ 30 min</span><span>🍽 3 servings</span></div>
    <button class="toggle-btn">View ingredients &amp; steps</button>
    <div class="chart-details">
      <h4>Ingredients</h4>
      <ul>
        <li>1 cup quinoa, rinsed</li>
        <li>1 can black beans, drained</li>
        <li>1 red bell pepper, diced</li>
        <li>1 cup corn kernels</li>
        <li>1 avocado, sliced</li>
        <li>Juice of 1 lime, olive oil, cumin, salt</li>
      </ul>
      <h4>Steps</h4>
      <ol>
        <li>Cook quinoa in 2 cups water, about 15 minutes, then fluff and cool slightly.</li>
        <li>Sauté bell pepper and corn with cumin for 5 minutes.</li>
        <li>Combine quinoa, beans, and sautéed vegetables.</li>
        <li>Dress with lime juice and olive oil, top with avocado.</li>
      </ol>
      <div class="why">Why this score: several components on different timers to coordinate, but a full protein-fiber-fat profile makes this one of the most nutritionally complete charts on file.</div>
    </div>
  </div>

  <!-- RECIPE 5 -->
  <div class="chart" data-category="intensive" data-score="9">
    <div class="chart-top">
      <div>
        <div class="chart-id">CHART NO. 05</div>
        <div class="chart-title">Baked Salmon with Roasted Vegetables</div>
      </div>
      <div class="rx-badge"><span class="num">9</span><span class="den">/10</span></div>
    </div>
    <span class="category-tag tag-intensive">Intensive Care</span>
    <p class="chart-desc">The Sunday-night reset before a hard week — omega-3s, timing, and an actual oven.</p>
    <div class="vitals">
      <div class="vital-row">
        <span class="vital-label">Difficulty · 4/5</span>
        <div class="bars"><div class="bar on-diff"></div><div class="bar on-diff"></div><div class="bar on-diff"></div><div class="bar on-diff"></div><div class="bar"></div></div>
      </div>
      <div class="vital-row">
        <span class="vital-label">Health · 5/5</span>
        <div class="bars"><div class="bar on-health"></div><div class="bar on-health"></div><div class="bar on-health"></div><div class="bar on-health"></div><div class="bar on-health"></div></div>
      </div>
    </div>
    <div class="chart-facts"><span>⏱ 40 min</span><span>🍽 2 servings</span></div>
    <button class="toggle-btn">View ingredients &amp; steps</button>
    <div class="chart-details">
      <h4>Ingredients</h4>
      <ul>
        <li>2 salmon fillets</li>
        <li>1 zucchini, sliced</li>
        <li>1 cup cherry tomatoes</li>
        <li>1 cup broccoli florets</li>
        <li>2 cloves garlic, minced</li>
        <li>Olive oil, lemon, salt, pepper, dried herbs</li>
      </ul>
      <h4>Steps</h4>
      <ol>
        <li>Preheat oven to 200°C (400°F).</li>
        <li>Toss vegetables with olive oil, garlic, salt, and pepper on a tray.</li>
        <li>Roast vegetables 10 minutes, then push to the sides and add salmon fillets, skin-down.</li>
        <li>Season salmon with lemon and herbs, roast 15–18 minutes until it flakes easily.</li>
      </ol>
      <div class="why">Why this score: timing salmon and vegetables to finish together takes real attention, and salmon's omega-3s make this chart hard to beat nutritionally.</div>
    </div>
  </div>

  <!-- RECIPE 6 -->
  <div class="chart" data-category="intensive" data-score="10">
    <div class="chart-top">
      <div>
        <div class="chart-id">CHART NO. 06</div>
        <div class="chart-title">Whole Wheat Bread &amp; Lentil Soup, Batch-Cooked</div>
      </div>
      <div class="rx-badge"><span class="num">10</span><span class="den">/10</span></div>
    </div>
    <span class="category-tag tag-intensive">Intensive Care</span>
    <p class="chart-desc">The full weekend project: home-baked bread and a pot of lentil soup that covers the whole week of rotations.</p>
    <div class="vitals">
      <div class="vital-row">
        <span class="vital-label">Difficulty · 5/5</span>
        <div class="bars"><div class="bar on-diff"></div><div class="bar on-diff"></div><div class="bar on-diff"></div><div class="bar on-diff"></div><div class="bar on-diff"></div></div>
      </div>
      <div class="vital-row">
        <span class="vital-label">Health · 5/5</span>
        <div class="bars"><div class="bar on-health"></div><div class="bar on-health"></div><div class="bar on-health"></div><div class="bar on-health"></div><div class="bar on-health"></div></div>
      </div>
    </div>
    <div class="chart-facts"><span>⏱ ~3 hrs (mostly rising/simmering)</span><span>🍽 6+ servings</span></div>
    <button class="toggle-btn">View ingredients &amp; steps</button>
    <div class="chart-details">
      <h4>Ingredients — Bread</h4>
      <ul>
        <li>3 cups whole wheat flour</li>
        <li>1 packet active dry yeast</li>
        <li>1 1/4 cups warm water</li>
        <li>1 tbsp honey, 1 tsp salt, 1 tbsp olive oil</li>
      </ul>
      <h4>Ingredients — Lentil Soup</h4>
      <ul>
        <li>2 cups red lentils, rinsed</li>
        <li>1 onion, 2 carrots, 2 celery stalks, diced</li>
        <li>2 cloves garlic, minced</li>
        <li>6 cups vegetable broth</li>
        <li>1 tsp cumin, 1 tsp turmeric, salt, pepper</li>
      </ul>
      <h4>Steps</h4>
      <ol>
        <li>Dissolve yeast and honey in warm water, let sit 10 minutes until foamy.</li>
        <li>Mix in flour, salt, and oil; knead 8–10 minutes until smooth. Let rise 1 hour.</li>
        <li>Shape the loaf, let rise 30 more minutes, then bake at 190°C (375°F) for 30–35 minutes.</li>
        <li>While the bread bakes, sauté onion, carrot, celery, and garlic until soft.</li>
        <li>Add lentils, broth, and spices; simmer 25 minutes until lentils break down.</li>
        <li>Portion soup into containers for the week; slice bread once cooled.</li>
      </ol>
      <div class="why">Why this score: kneading, proofing, and simmering timed against each other is real technique, and a fiber-and-plant-protein combination that reheats all week is as complete as this chart gets.</div>
    </div>
  </div>

</div>

<footer>
  UTN — FACULTY OF HEALTH SCIENCES · NUTRITION CHART SERIES · FOR PERSONAL USE, NOT A CLINICAL PRESCRIPTION
  THIS PAGE IS ALMOST THE PRODUCT FINAL ITS A PROTOTYPE!!! - THIS PAGE IS ALMOST THE PRODUCT FINAL ITS A PROTOTYPE!!! - THIS PAGE IS ALMOST THE PRODUCT FINAL ITS A PROTOTYPE!!!
</footer>

<script>
  document.querySelectorAll('.toggle-btn').forEach(btn=>{
    btn.addEventListener('click', ()=>{
      const details = btn.nextElementSibling;
      const open = details.classList.toggle('open');
      btn.textContent = open ? 'Hide ingredients & steps' : 'View ingredients & steps';
    });
  });

  const filterBtns = document.querySelectorAll('.filter-btn');
  const charts = document.querySelectorAll('.chart');
  filterBtns.forEach(btn=>{
    btn.addEventListener('click', ()=>{
      filterBtns.forEach(b=>b.classList.remove('active'));
      btn.classList.add('active');
      const filter = btn.dataset.filter;
      charts.forEach(chart=>{
        const show = filter === 'all' || chart.dataset.category === filter;
        chart.style.display = show ? '' : 'none';
      });
    });
  });
</script>

</body>
</html>
