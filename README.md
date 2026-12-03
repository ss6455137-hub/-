# -<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Life Mirror</title>
<link href="https://fonts.googleapis.com/css2?family=Nunito:wght@400;600;700;800&display=swap" rel="stylesheet">
<style>
  :root { color-scheme: light; padding-top: env(safe-area-inset-top, 0px); padding-bottom: env(safe-area-inset-bottom, 0px); }
  * { box-sizing: border-box; }
  body { margin: 0; min-height: 100vh; padding-bottom: 50px; color: #4a3552; font-family: "Nunito", "Segoe UI", Tahoma, Arial, sans-serif; background: linear-gradient(180deg, #ffe9f3 0%, #efe6ff 60%, #e3f3ff 100%); background-color: #ffe9f3; overflow-x: hidden; }
  header { text-align: center; color: #fff; padding: 28px 16px 60px; background: linear-gradient(120deg, #e8639c, #9f87ec); border-radius: 0 0 36px 36px; }
  header h1 { margin: 0; font-size: 2.1rem; font-weight: 800; }
  header p { margin: 4px 0 0; opacity: .95; }
  main { max-width: 520px; margin: -40px auto 0; padding: 0 14px; }

  .box { background: #fff; border-radius: 22px; padding: 22px; box-shadow: 0 10px 30px rgba(214,87,143,.18); animation: show .6s both; }
  @keyframes show { from { opacity: 0; transform: translateY(16px); } }
  .item { display: flex; align-items: center; gap: 12px; padding: 10px 0; }
  .icon { width: 44px; height: 44px; flex: none; border-radius: 14px; display: grid; place-items: center; font-size: 1.4rem; }
  .i1 { background: #ece6ff; } .i2 { background: #ffe5de; } .i3 { background: #daf5ec; }
  .item label { flex: 1; font-weight: 700; line-height: 1.3; }
  .item label small { display: block; font-weight: 400; color: #8c7594; font-size: .8rem; }
  .item input { width: 84px; padding: 9px; text-align: center; font: 700 1.05rem "Nunito", sans-serif; color: #4a3552; border: 2px solid #f0d9e7; border-radius: 12px; background: #fffafc; transition: border-color .2s, box-shadow .2s; }
  .item input:focus { outline: none; border-color: #9f87ec; box-shadow: 0 0 0 4px rgba(159,135,236,.2); }
  .bar { display: flex; height: 16px; border-radius: 10px; overflow: hidden; background: #f5e8f0; margin-top: 14px; }
  .bar div { height: 100%; transition: width .4s ease; }
  .c1 { background: #9f87ec; } .c2 { background: #f2a08a; } .c3 { background: #5ec9a8; }
  .info { display: flex; justify-content: space-between; margin-top: 6px; font-size: .9rem; color: #8c7594; font-weight: 600; }
  .info b { color: #d6578f; }
  button { font: 800 1.05rem "Nunito", sans-serif; padding: 11px 22px; border: 0; border-radius: 14px; color: #fff; background: #e8639c; cursor: pointer; box-shadow: 0 5px 0 #b03f72; transition: transform .1s, box-shadow .1s, background .2s; }
  button:hover { background: #ee74a8; }
  button:active { transform: translateY(5px); box-shadow: none; }
  #check { width: 100%; margin-top: 18px; }
  .purple { background: #9f87ec; box-shadow: 0 5px 0 #7a60cc; } .purple:hover { background: #ae98f2; }

  .item input.err { border-color: #e0507a; background: #fff0f4; animation: shakeIn .4s; }
  @keyframes shakeIn { 25% { transform: translateX(-5px); } 75% { transform: translateX(5px); } }

  /* ===== السحايب ===== */
  .cloud { --cloud: #fff; position: relative; display: none; margin: 52px 0 18px; padding: 26px 24px; border-radius: 64px; background: var(--cloud); filter: drop-shadow(0 10px 14px rgba(143,116,221,.25));
    animation: drift 1.8s cubic-bezier(.2,.8,.3,1) both, float 5s ease-in-out 1.8s infinite alternate; }
  .cloud::before, .cloud::after { content: ""; position: absolute; background: var(--cloud); border-radius: 50%; }
  .cloud::before { width: 92px; height: 80px; top: -34px; left: 14%; }
  .cloud::after { width: 120px; height: 100px; top: -48px; right: 12%; }
  .cloud > * { position: relative; z-index: 1; }
  .c-left { margin-right: 28px; } .c-right { margin-left: 28px; }
  @keyframes pop { from { opacity: 0; transform: scale(.7) translateY(30px); } }
  @keyframes drift { 0% { opacity: 0; transform: translate(var(--fx, -80px), 70px) scale(.7); } 55% { opacity: 1; transform: translate(calc(var(--fx, -80px) * -.1), -10px) scale(1.04); } 100% { opacity: 1; transform: none; } }
  .c-left { --fx: -90px; } .c-right { --fx: 90px; }
  .dots { width: 88px; margin: 30px 0 -8px; padding: 15px 0; border-radius: 40px; background: #fff; display: flex; justify-content: center; gap: 7px; filter: drop-shadow(0 8px 10px rgba(143,116,221,.25)); animation: drift 1s ease-out both; }
  .dots.r { margin-left: auto; }
  .dots i { width: 10px; height: 10px; border-radius: 50%; background: #cdbbf7; animation: hop 1s ease-in-out infinite; }
  .dots i:nth-child(2) { animation-delay: .15s; } .dots i:nth-child(3) { animation-delay: .3s; }
  @keyframes hop { 50% { transform: translateY(-7px); background: #e8639c; } }
  @keyframes float { from { transform: translateY(0); } to { transform: translateY(-7px); } }
  .good { --cloud: #e4f8ef; } .mid { --cloud: #fff3dc; } .bad { --cloud: #ffe4ec; }
  #cloud1 { text-align: center; }
  .big { font-size: 2.6rem; line-height: 1; display: block; }
  #cloud1 h2 { margin: 6px 0 4px; font-size: 1.5rem; font-weight: 800; }
  .good h2 { color: #2e9d77; } .mid h2 { color: #c98a1d; } .bad h2 { color: #d03e69; }
  #cloud1 p { margin: 4px 0; }
  #cloud2 h3, #cloud3 h3 { margin: 0 0 10px; text-align: center; color: #8f74dd; font-size: 1.2rem; }
  #cloud2 { --cloud: #f1ebff; } #cloud3 { --cloud: #e5f3ff; text-align: center; }
  .score { display: flex; align-items: center; gap: 14px; }
  .ring { position: relative; width: 84px; height: 84px; flex: none; }
  .ring svg { transform: rotate(-90deg); }
  .ring circle { fill: none; stroke-width: 10; stroke-linecap: round; }
  .ring .bg { stroke: #fff; }
  #arc { stroke-dasharray: 251.2; stroke-dashoffset: 251.2; transition: stroke-dashoffset .9s ease, stroke .3s; }
  .ring b { position: absolute; inset: 0; display: grid; place-items: center; font-size: 1.4rem; font-weight: 800; }
  .score p { margin: 0; font-size: .95rem; }
  .row { display: flex; align-items: center; gap: 8px; margin: 7px 0; font-size: .88rem; }
  .row span:first-child { width: 56px; font-weight: 700; }
  .track { flex: 1; height: 12px; background: #fff; border-radius: 8px; overflow: hidden; }
  .fill { height: 100%; width: 0; border-radius: 8px; transition: width .7s ease; }
  .row span:last-child { width: 82px; text-align: right; color: #7b6385; font-size: .8rem; }
  .goals { list-style: none; padding: 0; margin: 10px 0; }
  .goals li { display: flex; justify-content: space-between; background: #fff; border-radius: 12px; padding: 6px 12px; margin: 5px 0; font-size: .9rem; }
  .ok { color: #2e9d77; font-weight: 800; } .no { color: #d03e69; font-weight: 800; }
  .tips { list-style: none; margin: 8px 0 0; padding: 0; }
  .tips li { background: #fff; border-radius: 14px; padding: 7px 12px; margin: 6px 0; font-size: .9rem; }
  #cloud3 p { margin: 0 0 6px; font-size: 1.1rem; font-weight: 700; }
  #cloud3 button { margin: 8px 4px 0; padding: 9px 30px; }
  @media (prefers-reduced-motion: reduce) { * { animation: none !important; transition: none !important; } }
</style>
</head>
<body>
<header>
  <h1>🪞 Life Mirror</h1>
  <p>How balanced is your day? Let’s find out ✨</p>
</header>

<main>
  <div class="box">
    <div class="item"><div class="icon i2">💼</div>
      <label for="work">Work hours<small>cannot be 0 · up to 10 is ideal</small></label>
      <input type="number" id="work" min="0" max="24" step="0.5" placeholder="?"></div>
    <div class="item"><div class="icon i1">😴</div>
      <label for="sleep">Sleep hours<small>cannot be 0 · 7 or more is ideal</small></label>
      <input type="number" id="sleep" min="0" max="24" step="0.5" placeholder="?"></div>
    <div class="item"><div class="icon i3">🎮</div>
      <label for="leisure">Fun time<small>2 or more is ideal</small></label>
      <input type="number" id="leisure" min="0" max="24" step="0.5" placeholder="?"></div>

    <div class="bar"><div id="b2" class="c2"></div><div id="b1" class="c1"></div><div id="b3" class="c3"></div></div>
    <div class="info"><span>Total: <b id="total">0</b> / 24 h</span><span>Left: <b id="left">24</b> h</span></div>
    <button id="check">Check my day</button>
  </div>

  <!-- السحابة 1: النتيجة -->
  <div class="cloud c-left" id="cloud1"></div>

  <!-- السحابة 2: الشرح -->
  <div class="cloud c-right" id="cloud2">
    <h3>Here is why 🔍</h3>
    <div class="score">
      <div class="ring"><svg width="84" height="84" viewBox="0 0 96 96"><circle class="bg" cx="48" cy="48" r="40"></circle><circle id="arc" cx="48" cy="48" r="40"></circle></svg><b id="scoreNum">0</b></div>
      <p id="scoreText"></p>
    </div>
    <div id="dist" style="margin-top:10px"></div>
    <ul class="goals" id="goals"></ul>
    <ul class="tips" id="tips"></ul>
  </div>

  <!-- السحابة 3: نعيد ولا لأ -->
  <div class="cloud c-left" id="cloud3">
    <p id="askText">Wanna try again?</p>
    <button id="yes">Yes 🌸</button>
    <button id="no" class="purple">No 👋</button>
  </div>
</main>

<script>
  // same variables as the Java program
  var result, message, recom;

  function get(id) { return parseFloat(document.getElementById(id).value); }
  function r1(x) { return Math.round(x * 10) / 10; }
  function $(id) { return document.getElementById(id); }

  // live bar while typing
  function updateBar() {
    var work = get("work") || 0, sleep = get("sleep") || 0, leisure = get("leisure") || 0;
    var total = work + sleep + leisure, scale = Math.max(total, 24);
    $("b1").style.width = sleep / scale * 100 + "%";
    $("b2").style.width = work / scale * 100 + "%";
    $("b3").style.width = leisure / scale * 100 + "%";
    $("total").textContent = r1(total);
    $("left").textContent = r1(Math.max(0, 24 - total));
  }
  ["work", "sleep", "leisure"].forEach(function (id) { $(id).oninput = function () { this.classList.remove("err"); if ((id == "work" || id == "sleep") && this.value.trim() !== "" && parseFloat(this.value) <= 0) this.classList.add("err"); updateBar(); }; });

  // show a cloud with a small delay (restarts the animation each time)
  function reveal(id, delay) {
    var c = $(id);
    c.style.display = "block";
    c.style.setProperty("--d", delay + "s");
    c.style.animation = "none"; void c.offsetWidth; c.style.animation = "";
  }

  $("check").onclick = function () {
    // nobody can leave an empty field
    var empty = [];
    [["work", "Work hours"], ["sleep", "Sleep hours"], ["leisure", "Fun time"]].forEach(function (f) {
      var box = $(f[0]);
      box.classList.remove("err");
      if (box.value.trim() === "") { empty.push(f[1]); void box.offsetWidth; box.classList.add("err"); }
    });

    var work = get("work"), sleep = get("sleep"), leisure = get("leisure");
    var total = work + sleep + leisure;
    var emoji, type, valid = true;

    // same conditions as the Java program
    if (empty.length > 0) {
      valid = false; type = "bad"; emoji = "✋";
      result = "Oops! Something is missing";
      message = "Please fill in: " + empty.join(", ") + ".";
      recom = "Every field is required. Only Fun time can be 0.";
    }
    else if (isNaN(total) || work <= 0 || sleep <= 0 || leisure < 0 || total > 24) {
      valid = false; type = "bad"; emoji = "😵";
      result = "Oops! Invalid Input";
      message = total > 24 ? "Your hours add up to " + r1(total) + ", which is more than 24." :
        work <= 0 && sleep <= 0 ? "Work hours and sleep hours cannot be zero." :
        work <= 0 ? "Work hours cannot be zero." :
        sleep <= 0 ? "Sleep hours cannot be zero." : "Please enter valid numbers.";
      if (work <= 0) { void $("work").offsetWidth; $("work").classList.add("err"); }
      if (sleep <= 0) { void $("sleep").offsetWidth; $("sleep").classList.add("err"); }
      recom = "Work and sleep must always be more than 0.";
    }
    else if (work <= 10 && sleep >= 7 && leisure >= 2) {
      type = "good"; emoji = "🥳"; result = "Balanced";
      message = "Wow, your day is nicely balanced!";
      recom = "Keep it up, you’re doing great.";
    }
    else if (work <= 12 && sleep >= 5 && leisure >= 1) {
      type = "mid"; emoji = "🙂"; result = "Moderately Balanced";
      message = "Not bad, but your day needs a few tweaks.";
      recom = "Try to share your time better between work, sleep and fun.";
    }
    else {
      type = "bad"; emoji = "😿"; result = "Not Balanced";
      message = "Hmm, your day feels a bit off.";
      recom = "Give yourself more time to rest.";
    }

    var c1 = $("cloud1");
    c1.className = "cloud c-left " + type;
    c1.innerHTML = '<span class="big">' + emoji + "</span><h2>" + result + "</h2><p>" + message + "</p><p><b>Tip:</b> " + recom + "</p>";
    run++; clearDots(); var my = run;
    $("cloud2").style.display = "none"; $("cloud3").style.display = "none";
    reveal("cloud1", 0); focusOn("cloud1");

    
    

    
    
    // messages float in one by one: result, then explanation, then the question
    setTimeout(function () {
      if (my != run) return;
      if (valid) {
        think("cloud2", 1200, my, function () {
          analyze(work, sleep, leisure, total);
          reveal("cloud2", 0); focusOn("cloud2");
          setTimeout(function () { if (my == run) think("cloud3", 1100, my, showAsk); }, 3200);
        });
      } else {
        think("cloud3", 1100, my, showAsk);
      }
    }, 2600);
  };

  // ===== the explanation cloud =====
  function analyze(work, sleep, leisure, total) {
    // balance score: average of how close we are to the 3 goals (each from 0 to 1)
    var sSleep = Math.min(1, sleep / 7);
    var sWork = work <= 10 ? 1 : Math.max(0, 1 - (work - 10) / 6);
    var sLeis = Math.min(1, leisure / 2);
    var score = Math.round((sSleep + sWork + sLeis) / 3 * 100);
    var color = score >= 85 ? "#3fbf94" : score >= 60 ? "#f0b44c" : "#e0507a";
    $("scoreNum").textContent = score;
    $("arc").style.stroke = color;
    $("arc").style.strokeDashoffset = 251.2 * (1 - score / 100);
    $("scoreText").textContent = score >= 85 ? "Balance score: awesome, almost every goal is met!" : score >= 60 ? "Balance score: pretty good, just a little tuning." : "Balance score: far from the goals, time to rearrange.";

    // how the day is split
    var rest = 24 - total;
    var parts = [["Sleep", sleep, "#9f87ec"], ["Work", work, "#f2a08a"], ["Fun", leisure, "#5ec9a8"], ["Free", rest, "#d9c9e0"]];
    $("dist").innerHTML = parts.map(function (p) {
      var pct = r1(p[1] / 24 * 100);
      return '<div class="row"><span>' + p[0] + '</span><div class="track"><div class="fill" style="background:' + p[2] + '" data-w="' + pct + '"></div></div><span>' + pct + '% · ' + r1(p[1]) + 'h</span></div>';
    }).join("");
    setTimeout(function () { document.querySelectorAll(".fill").forEach(function (f) { f.style.width = f.dataset.w + "%"; }); }, 80);

    // goals check
    var g = [["😴 Sleep: " + r1(sleep) + "h (goal 7h+)", sleep >= 7], ["💼 Work: " + r1(work) + "h (goal up to 10h)", work <= 10], ["🎮 Fun: " + r1(leisure) + "h (goal 2h+)", leisure >= 2]];
    $("goals").innerHTML = g.map(function (x) { return "<li><span>" + x[0] + '</span><span class="' + (x[1] ? "ok" : "no") + '">' + (x[1] ? "✓" : "✗") + "</span></li>"; }).join("");

    // friendly tips
    var tips = [];
    if (sleep < 7) tips.push("😴 Sleep " + r1(7 - sleep) + " more hour(s) to reach 7.");
    if (work > 10) tips.push("💼 Cut " + r1(work - 10) + " hour(s) of work to get down to 10.");
    if (leisure < 2) tips.push("🎮 Add " + r1(2 - leisure) + " hour(s) of fun to reach 2.");
    if (work > 10 && sleep < 7) tips.push("🔁 Move " + r1(Math.min(work - 10, 7 - sleep)) + "h from work to sleep, the total stays the same.");
    if (rest > 0) tips.push("⏳ You still have " + r1(rest) + "h unplanned, use them wisely.");
    if (tips.length == 0) tips.push("🌟 All goals met, keep this up!");
    $("tips").innerHTML = tips.map(function (t) { return "<li>" + t + "</li>"; }).join("");
  }

  var run = 0;

  // three bouncing dots, like someone is typing
  function think(id, ms, my, cb) {
    var d = document.createElement("div");
    d.className = "dots " + ($(id).classList.contains("c-right") ? "r" : "");
    d.innerHTML = "<i></i><i></i><i></i>";
    $(id).parentNode.insertBefore(d, $(id));
    focusOn(d);
    setTimeout(function () { d.remove(); if (my == run) cb(); }, ms);
  }
  function clearDots() { document.querySelectorAll(".dots").forEach(function (d) { d.remove(); }); }
  function focusOn(x) {
    var e = typeof x == "string" ? $(x) : x;
    setTimeout(function () { e.scrollIntoView({ behavior: "smooth", block: "center" }); }, 200);
  }
  function showAsk() {
    $("askText").textContent = "Wanna try again?";
    $("yes").style.display = $("no").style.display = "inline-block";
    reveal("cloud3", 0); focusOn("cloud3");
  }

  // Yes: clear everything and start again
  $("yes").onclick = function () {
    ["work", "sleep", "leisure"].forEach(function (id) { $(id).value = ""; $(id).classList.remove("err"); });
    updateBar();
    run++; clearDots();
    ["cloud1", "cloud2", "cloud3"].forEach(function (id) { $(id).style.display = "none"; });
    window.scrollTo({ top: 0, behavior: "smooth" });
    $("work").focus();
  };

  // No: say goodbye
  $("no").onclick = function () {
    $("askText").textContent = "Thanks for stopping by! 👋 See you soon.";
    $("yes").style.display = $("no").style.display = "none";
  };
</script>
</body>
</html>
تنظيم الوقت و عمله علي هيئه روتين و يعرفك اي الصح ليك
