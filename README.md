<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Dive Logbook Calculator (NOAA Group Letter)</title>
  <style>
    body { font-family: system-ui, -apple-system, Segoe UI, Roboto, Arial, sans-serif; max-width: 920px; margin: 24px auto; padding: 0 16px; }
    .card { border: 1px solid #ddd; border-radius: 12px; padding: 16px; margin: 12px 0; }
    label { display:block; margin: 10px 0 6px; font-weight: 600; }
    input, select { width: 100%; padding: 10px; border: 1px solid #ccc; border-radius: 10px; font-size: 16px; }
    button { padding: 10px 14px; border: 0; border-radius: 10px; font-size: 16px; cursor: pointer; background:#111; color:#fff; }
    .row { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }
    .row3 { display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 12px; }
    .out { font-size: 18px; line-height: 1.5; }
    .muted { color: #555; font-size: 13px; line-height: 1.4; }
    code { background: #f6f6f6; padding: 2px 6px; border-radius: 6px; }
    .readonly { background: #fafafa; }
  </style>
</head>
<body>

<h1>Dive Logbook Calculator</h1>
<p class="muted">
  Enter your dive times like a logbook. The calculator computes <b>Bottom Time</b> and <b>Total Run Time</b>,
  and estimates NOAA end-of-dive <b>Repetitive Group Letter</b> using Chart 1 style lookup (bottom time + depth row).
</p>

<div class="card">
  <div class="row">
    <div>
      <label for="leftSurface">Left Surface (start descent)</label>
      <input id="leftSurface" type="time" value="09:00" />
    </div>
    <div>
      <label for="reachedBottom">Reached Bottom (arrive at depth)</label>
      <input id="reachedBottom" type="time" value="09:05" />
    </div>
  </div>

  <div class="row">
    <div>
      <label for="leftBottom">Left Bottom (start ascent)</label>
      <input id="leftBottom" type="time" value="09:30" />
    </div>
    <div>
      <label for="backSurface">Back on Surface (end dive)</label>
      <input id="backSurface" type="time" value="09:40" />
    </div>
  </div>

  <div class="row">
    <div>
      <label for="depth">Max depth (fsw)</label>
      <input id="depth" type="number" min="1" step="1" value="60" />
    </div>
    <div>
      <label for="rounding">Rounding</label>
      <select id="rounding">
        <option value="ceil" selected>Round UP (conservative)</option>
        <option value="none">No rounding</option>
      </select>
    </div>
  </div>

  <div class="row3">
    <div>
      <label for="bottomTime">Bottom Time (min)</label>
      <input id="bottomTime" class="readonly" type="text" readonly value="—" />
    </div>
    <div>
      <label for="totalRunTime">Total Run Time (min)</label>
      <input id="totalRunTime" class="readonly" type="text" readonly value="—" />
    </div>
    <div>
      <label for="noaaGroup">NOAA Group Letter</label>
      <input id="noaaGroup" class="readonly" type="text" readonly value="—" />
    </div>
  </div>

  <div style="margin-top:12px;">
    <button id="calcBtn">Calculate</button>
  </div>

  <p class="muted" style="margin-top:10px;">
    Supported NOAA Chart 1 depth rows: <code>40, 45, 50, 55, 60, 70, 80, 90, 100, 110, 120, 130</code>.
    Depths between rows are rounded up to the next deeper row.
  </p>
</div>

<div class="card">
  <div class="out" id="output">Enter values and click Calculate.</div>
</div>

<script>
/**
 * NOAA Chart 1 (subset) — max dive times (minutes) for group letters A..(last available) per depth row.
 * This implementation uses "bottom time" as the table time input (common planning approximation).
 */
const NOAA_CHART1 = {
  40:  [12,20,27,36,44,53,63,73,84,95,108,121,135,151,163], // A..O
  45:  [11,17,24,31,39,46,55,63,72,82,92,102,114,125],     // A..N
  50:  [9,15,21,28,34,41,48,56,63,71,80,89,92],            // A..M
  55:  [8,14,19,25,31,37,43,50,56,63,71,74],               // A..L
  60:  [7,12,17,22,28,33,39,45,51,57,60],                  // A..K
  70:  [6,10,14,19,23,28,32,37,42,47,48],                  // A..K
  80:  [5,9,12,16,20,24,28,32,36,39],                      // A..J
  90:  [4,7,11,14,17,21,24,28,30],                         // A..I
  100: [4,6,9,12,15,18,21,25],                             // A..H
  110: [3,6,8,11,14,16,19,20],                             // A..H
  120: [3,5,7,10,12,15],                                   // A..F
  130: [2,4,6,9,10]                                        // A..E
};

const GROUPS = "ABCDEFGHIJKLMNOPQRSTUVWXYZ".split("");

function minutesBetweenTimesHHMM(startHHMM, endHHMM) {
  const [sh, sm] = startHHMM.split(":").map(Number);
  const [eh, em] = endHHMM.split(":").map(Number);
  const start = sh * 60 + sm;
  let end = eh * 60 + em;
  if (end < start) end += 24 * 60; // crossed midnight
  return end - start;
}

function nextDeeperSupportedDepth(depthFsw) {
  const depths = Object.keys(NOAA_CHART1).map(Number).sort((a,b)=>a-b);
  for (const d of depths) if (depthFsw <= d) return d;
  return null;
}

function findGroupLetter(depthRow, diveMinutes) {
  const limits = NOAA_CHART1[depthRow];
  for (let i = 0; i < limits.length; i++) {
    if (diveMinutes <= limits[i]) return GROUPS[i];
  }
  return null;
}

function roundIf(value, mode) {
  return (mode === "ceil") ? Math.ceil(value) : value;
}

document.getElementById("calcBtn").addEventListener("click", () => {
  const leftSurface   = document.getElementById("leftSurface").value;
  const reachedBottom = document.getElementById("reachedBottom").value;
  const leftBottom    = document.getElementById("leftBottom").value;
  const backSurface   = document.getElementById("backSurface").value;

  const depth = Number(document.getElementById("depth").value);
  const rounding = document.getElementById("rounding").value;

  if (!leftSurface || !reachedBottom || !leftBottom || !backSurface) {
    document.getElementById("output").innerText = "Please fill in all four time fields.";
    return;
  }
  if (!(depth > 0)) {
    document.getElementById("output").innerText = "Please enter a valid max depth.";
    return;
  }

  // Segment times
  const descentTime = minutesBetweenTimesHHMM(leftSurface, reachedBottom);
  const bottomTimeRaw = minutesBetweenTimesHHMM(reachedBottom, leftBottom);
  const ascentTime = minutesBetweenTimesHHMM(leftBottom, backSurface);
  const totalRunRaw = minutesBetweenTimesHHMM(leftSurface, backSurface);

  // Basic consistency check: total should equal sum of segments if no midnight weirdness between segments
  const segSum = descentTime + bottomTimeRaw + ascentTime;

  const bottomTime = roundIf(bottomTimeRaw, rounding);
  const totalRun = roundIf(totalRunRaw, rounding);

  document.getElementById("bottomTime").value = `${bottomTime} min`;
  document.getElementById("totalRunTime").value = `${totalRun} min`;

  const depthRow = nextDeeperSupportedDepth(depth);
  if (depthRow === null) {
    document.getElementById("noaaGroup").value = "—";
    document.getElementById("output").innerHTML =
      `Depth ${depth} fsw is deeper than this calculator’s supported NOAA Chart 1 range (max 130 fsw).`;
    return;
  }

  const group = findGroupLetter(depthRow, bottomTime);
  document.getElementById("noaaGroup").value = group ? group : "—";

  let html = "";
  html += `<b>Logbook breakdown</b><br/>`;
  html += `Descent time (Left Surface → Reached Bottom): <b>${descentTime} min</b><br/>`;
  html += `Bottom time (Reached Bottom → Left Bottom): <b>${bottomTime} min</b> (${rounding === "ceil" ? "rounded up" : "not rounded"})<br/>`;
  html += `Ascent time (Left Bottom → Back on Surface): <b>${ascentTime} min</b><br/>`;
  html += `Total run time (Left Surface → Back on Surface): <b>${totalRun} min</b> (${rounding === "ceil" ? "rounded up" : "not rounded"})<br/>`;
  html += `Max depth: <b>${depth} fsw</b> (NOAA row used: <b>${depthRow} fsw</b>)<br/><br/>`;

  if (group) {
    html += `<b>NOAA end-of-dive group:</b> <b>${group}</b><br/>`;
  } else {
    html += `<b>Beyond no-stop limit</b> for ${depthRow} fsw at bottom time ${bottomTime} min (would require decompression planning).<br/>`;
  }

  if (Math.abs(segSum - totalRunRaw) > 1) {
    html += `<br/><span class="muted">Note: Your segment times don’t sum closely to total runtime. This can happen if times cross midnight between segments. If that’s not intended, double-check your inputs.</span>`;
  }

  document.getElementById("output").innerHTML = html;
});
</script>

</body>
</html>
