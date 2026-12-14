**Breath-First Search**
## 1）动画

### 动画1

> 类似 树 的 层序遍历
```viz
<div class="stage" style="height:400px;background:#fbfbfd;border:1px solid #e3e7ef">
  <canvas id="bfs-canvas" width="820" height="500" style="display:block;width:100%;max-width:820px;margin:0 auto;height:auto"></canvas>
  <div style="position:absolute;left:0;right:0;bottom:8px;display:flex;align-items:center;justify-content:center;gap:10px">
    <button id="bfs-prev" type="button" aria-label="上一步" style="width:34px;height:34px;border-radius:50%;border:0;background:#b9bec7;color:#fff;font-size:12px;line-height:1;cursor:pointer;padding:0">&#9198;</button>
    <button id="bfs-play" type="button" aria-label="播放" style="width:34px;height:34px;border-radius:50%;border:0;background:#b9bec7;color:#fff;font-size:12px;line-height:1;cursor:pointer;padding:0">&#9654;</button>
    <button id="bfs-next" type="button" aria-label="下一步" style="width:34px;height:34px;border-radius:50%;border:0;background:#b9bec7;color:#fff;font-size:12px;line-height:1;cursor:pointer;padding:0">&#9197;</button>
    <span id="bfs-readout" style="font-size:12px;color:#7a828f;margin-left:2px">1 / 15</span>
  </div>
</div>
<p class="caption" id="bfs-caption" style="margin-top:8px;color:#5b6470;font-size:13px"></p>
<script>
(function () {
  const canvas = document.getElementById('bfs-canvas');
  const ctx = canvas.getContext('2d');
  const readout = document.getElementById('bfs-readout');
  const caption = document.getElementById('bfs-caption');
  const prevBtn = document.getElementById('bfs-prev');
  const playBtn = document.getElementById('bfs-play');
  const nextBtn = document.getElementById('bfs-next');

  const P = {
    A: [400, 40], B: [230, 120], C: [400, 120], D: [600, 120],
    E: [120, 210], F: [250, 210],
    G: [320, 210], H: [430, 210], I: [540, 210],
    J: [280, 300], K: [370, 300],
    L: [650, 210], M: [610, 300], N: [700, 300]
  };
  const EDGES = [
    ['A','B'],['A','C'],['A','D'],
    ['B','E'],['B','F'],
    ['C','G'],['C','H'],['C','I'],
    ['G','J'],['G','K'],
    ['D','L'],['L','M'],['L','N']
  ];
  // 每一步：访问的结点 + 操作完后的队列
  const STEPS = [
    { visit: null, queue: [] },
    { visit: 'A', queue: ['B','C','D'] },
    { visit: 'B', queue: ['C','D','E','F'] },
    { visit: 'C', queue: ['D','E','F','G','H','I'] },
    { visit: 'D', queue: ['E','F','G','H','I','L'] },
    { visit: 'E', queue: ['F','G','H','I','L'] },
    { visit: 'F', queue: ['G','H','I','L'] },
    { visit: 'G', queue: ['H','I','L','J','K'] },
    { visit: 'H', queue: ['I','L','J','K'] },
    { visit: 'I', queue: ['L','J','K'] },
    { visit: 'L', queue: ['J','K','M','N'] },
    { visit: 'J', queue: ['K','M','N'] },
    { visit: 'K', queue: ['M','N'] },
    { visit: 'M', queue: ['N'] },
    { visit: 'N', queue: [] }
  ];

  const C = { line: '#2f3237', node: '#ffffff', black: '#1f2328', red: '#e63946', text: '#1f2328', sub: '#6b7280' };
  const R = 17;
  const QY = 400, QW = 62, QH = 38, QX = 110, QGAP = 8;

  let step = 0, fromStep = 0, t = 1, raf = null, timer = null;

  function visitedAt(s) {
    const set = new Set();
    for (let i = 1; i <= s; i++) if (STEPS[i].visit) set.add(STEPS[i].visit);
    return set;
  }
  function colorAt(name, s) {
    if (s >= 1 && STEPS[s].visit === name) return C.black;
    return visitedAt(s).has(name) ? C.red : C.node;
  }
  function hex2rgb(h) { return [parseInt(h.slice(1,3),16), parseInt(h.slice(3,5),16), parseInt(h.slice(5,7),16)]; }
  function lerp(a, b, k) {
    const A = hex2rgb(a), B = hex2rgb(b);
    return 'rgb(' + Math.round(A[0]+(B[0]-A[0])*k) + ',' + Math.round(A[1]+(B[1]-A[1])*k) + ',' + Math.round(A[2]+(B[2]-A[2])*k) + ')';
  }
  function ease(k) { return k < 0.5 ? 2*k*k : 1 - Math.pow(-2*k+2, 2)/2; }

  function arrow(x1, y1, x2, y2, color, width) {
    const dx = x2 - x1, dy = y2 - y1, len = Math.hypot(dx, dy) || 1;
    const ux = dx / len, uy = dy / len;
    const sx = x1 + ux * (R + 2), sy = y1 + uy * (R + 2);
    const ex = x2 - ux * (R + 6), ey = y2 - uy * (R + 6);
    ctx.strokeStyle = color; ctx.lineWidth = width;
    ctx.beginPath(); ctx.moveTo(sx, sy); ctx.lineTo(ex, ey); ctx.stroke();
    const a = Math.atan2(uy, ux);
    ctx.fillStyle = color;
    ctx.beginPath();
    ctx.moveTo(ex, ey);
    ctx.lineTo(ex - 11 * Math.cos(a - 0.4), ey - 11 * Math.sin(a - 0.4));
    ctx.lineTo(ex - 11 * Math.cos(a + 0.4), ey - 11 * Math.sin(a + 0.4));
    ctx.closePath(); ctx.fill();
  }

  function paint() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);
    const k = ease(t);
    const s0 = fromStep, s1 = step;
    const v0 = visitedAt(s0), v1 = visitedAt(s1);

    for (const [u, v] of EDGES) {
      const h0 = v0.has(u) && v0.has(v);
      const h1 = v1.has(u) && v1.has(v);
      const color = (h0 === h1) ? (h1 ? C.red : C.line) : lerp(h1 ? C.line : C.red, h1 ? C.red : C.line, k);
      arrow(P[u][0], P[u][1], P[v][0], P[v][1], color, 1.5 + (h1 ? 0.5 : 0) * k);
    }

    for (const name in P) {
      const [x, y] = P[name];
      const c0 = colorAt(name, s0), c1 = colorAt(name, s1);
      const fill = c0 === c1 ? c1 : lerp(c0, c1, k);
      ctx.beginPath(); ctx.arc(x, y, R, 0, Math.PI * 2);
      ctx.fillStyle = fill; ctx.fill();
      ctx.strokeStyle = C.line; ctx.lineWidth = 1.5; ctx.stroke();
      ctx.fillStyle = c1 === C.node ? C.text : '#ffffff';
      ctx.font = '13px sans-serif';
      ctx.textAlign = 'center'; ctx.textBaseline = 'middle';
      ctx.fillText(name, x, y + 1);
    }

    // 队列
    const q = STEPS[s1].queue;
    ctx.fillStyle = C.sub; ctx.font = '12px sans-serif'; ctx.textAlign = 'left';
    ctx.fillText('队列', QX - 42, QY + QH / 2 + 4);
    for (let i = 0; i < 6; i++) {
      const x = QX + i * (QW + QGAP);
      ctx.fillStyle = i < q.length ? '#ffe8cc' : '#ffffff';
      ctx.strokeStyle = C.line; ctx.lineWidth = 1.2;
      ctx.beginPath(); ctx.rect(x, QY, QW, QH); ctx.fill(); ctx.stroke();
      if (q[i]) {
        ctx.fillStyle = C.text; ctx.font = '15px sans-serif';
        ctx.textAlign = 'center'; ctx.textBaseline = 'middle';
        ctx.fillText(q[i], x + QW / 2, QY + QH / 2 + 1);
      }
    }
    if (q.length) {
      ctx.fillStyle = C.sub; ctx.font = '11px sans-serif';
      ctx.fillText('front', QX - 8, QY + QH + 20);
      ctx.fillText('rear', QX + Math.min(q.length, 6) * (QW + QGAP) - 34, QY + QH + 20);
    }

    readout.textContent = (s1 + 1) + ' / ' + STEPS.length;
    prevBtn.style.opacity = s1 === 0 ? '0.45' : '1';
    nextBtn.style.opacity = s1 === STEPS.length - 1 ? '0.45' : '1';

    if (s1 === 0) {
      caption.textContent = '把起点 A 入队，准备开始广度优先搜索。';
    } else {
      const seq = STEPS.slice(1, s1 + 1).map(s => s.visit).join(' → ');
      caption.textContent = '出队访问：' + seq + (s1 < STEPS.length - 1 ? ' …' : '（完成）');
    }
  }

  function frame(ts) {
    if (!frame.start) frame.start = ts;
    const p = Math.min(1, (ts - frame.start) / 380);
    t = p; paint();
    if (p < 1) raf = requestAnimationFrame(frame);
    else { t = 1; raf = null; frame.start = 0; }
  }

  function go(next) {
    if (next < 0 || next > STEPS.length - 1 || next === step) return;
    cancelAnimationFrame(raf);
    fromStep = step; step = next; t = 0; frame.start = 0;
    raf = requestAnimationFrame(frame);
  }

  function stopPlay() { if (timer) { clearInterval(timer); timer = null; } playBtn.innerHTML = '&#9654;'; }
  function startPlay() {
    stopPlay();
    if (step >= STEPS.length - 1) go(0);
    playBtn.innerHTML = '&#10074;&#10074;';
    timer = setInterval(function () {
      if (step >= STEPS.length - 1) { stopPlay(); return; }
      go(step + 1);
    }, 1100);
  }

  prevBtn.addEventListener('click', function () { stopPlay(); go(step - 1); });
  nextBtn.addEventListener('click', function () { stopPlay(); go(step + 1); });
  playBtn.addEventListener('click', function () { if (timer) stopPlay(); else startPlay(); });

  paint();
})();
</script>
```

### 动画2

> 从 A 出发，按“先入队先出队”的顺序访问

```viz
<div class="stage" style="height:380px;background:#fbfbfd;border:1px solid #e3e7ef">
  <canvas id="bg-canvas" width="760" height="420" style="display:block;width:100%;max-width:760px;margin:0 auto;height:auto"></canvas>
  <div style="position:absolute;left:0;right:0;bottom:8px;display:flex;align-items:center;justify-content:center;gap:10px">
    <button id="bg-prev" type="button" aria-label="上一步" style="width:34px;height:34px;border-radius:50%;border:0;background:#b9bec7;color:#fff;font-size:12px;line-height:1;cursor:pointer;padding:0">&#9198;</button>
    <button id="bg-play" type="button" aria-label="播放" style="width:34px;height:34px;border-radius:50%;border:0;background:#b9bec7;color:#fff;font-size:12px;line-height:1;cursor:pointer;padding:0">&#9654;</button>
    <button id="bg-next" type="button" aria-label="下一步" style="width:34px;height:34px;border-radius:50%;border:0;background:#b9bec7;color:#fff;font-size:12px;line-height:1;cursor:pointer;padding:0">&#9197;</button>
    <span id="bg-readout" style="font-size:12px;color:#7a828f;margin-left:2px">1 / 10</span>
  </div>
</div>
<script>
(function () {
  var canvas = document.getElementById('bg-canvas');
  var ctx = canvas.getContext('2d');
  var readout = document.getElementById('bg-readout');
  var prevBtn = document.getElementById('bg-prev');
  var playBtn = document.getElementById('bg-play');
  var nextBtn = document.getElementById('bg-next');

  var P = { A:[250,55], B:[95,140], C:[70,290], I:[160,250], D:[345,290], E:[450,240], F:[430,70], G:[300,155], H:[395,190] };
  var EDGES = [['A','B'],['A','F'],['B','C'],['B','I'],['B','G'],['C','I'],['C','D'],['D','I'],['D','G'],['D','H'],['D','E'],['E','H'],['E','F'],['F','G'],['G','H']];
  var ORDER = ['A','B','F','C','G','I','E','D','H'];
  var LEVEL = { A:0, B:1, F:1, C:2, G:2, I:2, E:2, D:3, H:3 };
  var QUEUE = [
    [],
    ['B','F'],
    ['F','C','G','I'],
    ['C','G','I','E'],
    ['G','I','E','D'],
    ['I','E','D','H'],
    ['E','D','H'],
    ['D','H'],
    ['H'],
    []
  ];
  var R = 17, step = 0, timer = null, raf = null, fromStep = 0, t = 1;

  function visitedAt(s) { var set = {}; for (var i = 1; i <= s; i++) set[ORDER[i-1]] = true; return set; }

  function arrow(x1, y1, x2, y2, color, width) {
    var dx = x2 - x1, dy = y2 - y1, len = Math.sqrt(dx*dx + dy*dy) || 1;
    var ux = dx/len, uy = dy/len;
    var sx = x1 + ux*(R+2), sy = y1 + uy*(R+2), ex = x2 - ux*(R+6), ey = y2 - uy*(R+6);
    ctx.strokeStyle = color; ctx.lineWidth = width;
    ctx.beginPath(); ctx.moveTo(sx, sy); ctx.lineTo(ex, ey); ctx.stroke();
    var a = Math.atan2(uy, ux);
    ctx.fillStyle = color; ctx.beginPath(); ctx.moveTo(ex, ey);
    ctx.lineTo(ex - 9*Math.cos(a-0.45), ey - 9*Math.sin(a-0.45));
    ctx.lineTo(ex - 9*Math.cos(a+0.45), ey - 9*Math.sin(a+0.45));
    ctx.closePath(); ctx.fill();
  }

  function draw(s) {
    var vis = visitedAt(s), cur = s > 0 ? ORDER[s-1] : null;
    ctx.strokeStyle = '#9aa1ad'; ctx.lineWidth = 1.2;
    for (var e = 0; e < EDGES.length; e++) {
      var a = P[EDGES[e][0]], b = P[EDGES[e][1]];
      var both = vis[EDGES[e][0]] && vis[EDGES[e][1]];
      arrow(a[0], a[1], b[0], b[1], both ? '#f1a5ad' : '#9aa1ad', both ? 2 : 1.2);
    }
    for (var name in P) {
      var p = P[name];
      ctx.beginPath(); ctx.arc(p[0], p[1], R, 0, Math.PI*2);
      ctx.fillStyle = name === cur ? '#1f2328' : (vis[name] ? '#ffe3e3' : '#ffffff');
      ctx.fill();
      ctx.strokeStyle = name === cur ? '#1f2328' : (vis[name] ? '#e63946' : '#5b6470');
      ctx.lineWidth = name === cur ? 2.5 : 1.6; ctx.stroke();
      ctx.fillStyle = name === cur ? '#ffffff' : '#1f2328';
      ctx.font = 'bold 13px sans-serif'; ctx.textAlign = 'center'; ctx.textBaseline = 'middle';
      ctx.fillText(name, p[0], p[1] + 1);
    }
    var q = QUEUE[s] || [];
    var qw = 54, gap = 6, total = q.length * qw + Math.max(0, q.length-1) * gap;
    var qx = (canvas.width - total) / 2, qy = 352;
    ctx.font = '12px sans-serif'; ctx.textAlign = 'left'; ctx.fillStyle = '#6b7280';
    ctx.fillText('队列 front →', qx - 78, qy + 19);
    for (var i = 0; i < q.length; i++) {
      var x = qx + i*(qw+gap);
      ctx.fillStyle = '#ffffff'; ctx.strokeStyle = '#c9cfd8'; ctx.lineWidth = 1;
      ctx.beginPath(); ctx.rect(x, qy, qw, 38); ctx.fill(); ctx.stroke();
      ctx.fillStyle = '#1f2328'; ctx.font = 'bold 13px sans-serif'; ctx.textAlign = 'center';
      ctx.fillText(q[i], x + qw/2, qy + 20);
    }
    ctx.textAlign = 'left'; ctx.font = '12px sans-serif'; ctx.fillStyle = '#5b6470';
    var msg = '初始：队列空，visited 全为 0。';
    if (s > 0) {
      msg = '出队 ' + ORDER[s-1] + '（第 ' + LEVEL[ORDER[s-1]] + ' 层），未访问邻接点按序入队；队首变为 ' + ((QUEUE[s] && QUEUE[s][0]) || '空') + '。';
    }
    ctx.fillText(msg, 8, 404);
  }

  function paint() { ctx.clearRect(0, 0, canvas.width, canvas.height); draw(step); }
  function go(next) {
    if (next < 0 || next > ORDER.length || next === step) return;
    step = next; paint();
    readout.textContent = (step + 1) + ' / ' + (ORDER.length + 1);
    prevBtn.style.opacity = step === 0 ? '0.45' : '1';
    nextBtn.style.opacity = step === ORDER.length ? '0.45' : '1';
  }
  function stopPlay() { if (timer) { clearInterval(timer); timer = null; } playBtn.innerHTML = '&#9654;'; }
  function startPlay() {
    stopPlay(); if (step >= ORDER.length) go(0);
    playBtn.innerHTML = '&#10074;&#10074;';
    timer = setInterval(function () { if (step >= ORDER.length) { stopPlay(); return; } go(step + 1); }, 1500);
  }
  prevBtn.addEventListener('click', function () { stopPlay(); go(step - 1); });
  nextBtn.addEventListener('click', function () { stopPlay(); go(step + 1); });
  playBtn.addEventListener('click', function () { if (timer) stopPlay(); else startPlay(); });

  readout.textContent = '1 / ' + (ORDER.length + 1);
  prevBtn.style.opacity = '0.45';
  paint();
})();
</script>
```

### 动画3

> 用邻接矩阵 + 队列完成 BFS

```viz
<div class="stage" style="height:430px;background:#fbfbfd;border:1px solid #e3e7ef">
  <canvas id="bm-canvas" width="760" height="480" style="display:block;width:100%;max-width:760px;margin:0 auto;height:auto"></canvas>
  <div style="position:absolute;left:0;right:0;bottom:8px;display:flex;align-items:center;justify-content:center;gap:10px">
    <button id="bm-prev" type="button" aria-label="上一步" style="width:34px;height:34px;border-radius:50%;border:0;background:#b9bec7;color:#fff;font-size:12px;line-height:1;cursor:pointer;padding:0">&#9198;</button>
    <button id="bm-play" type="button" aria-label="播放" style="width:34px;height:34px;border-radius:50%;border:0;background:#b9bec7;color:#fff;font-size:12px;line-height:1;cursor:pointer;padding:0">&#9654;</button>
    <button id="bm-next" type="button" aria-label="下一步" style="width:34px;height:34px;border-radius:50%;border:0;background:#b9bec7;color:#fff;font-size:12px;line-height:1;cursor:pointer;padding:0">&#9197;</button>
    <span id="bm-readout" style="font-size:12px;color:#7a828f;margin-left:2px">1 / 10</span>
  </div>
</div>
<script>
(function () {
  var canvas = document.getElementById('bm-canvas');
  var ctx = canvas.getContext('2d');
  var readout = document.getElementById('bm-readout');
  var prevBtn = document.getElementById('bm-prev');
  var playBtn = document.getElementById('bm-play');
  var nextBtn = document.getElementById('bm-next');

  var V = ['A','B','C','D','E','F','G','H','I'];
  var M = [
    [0,1,0,0,0,1,0,0,0],
    [1,0,1,0,0,0,1,0,1],
    [0,1,0,1,0,0,0,0,1],
    [0,0,1,0,1,0,1,1,1],
    [0,0,0,1,0,1,0,1,0],
    [1,0,0,0,1,0,1,0,0],
    [0,1,0,1,0,1,0,1,0],
    [0,0,0,1,1,0,1,0,0],
    [0,1,1,1,0,0,0,0,0]
  ];
  var ORDER = ['A','B','F','C','G','I','E','D','H'];
  var QUEUE = [
    [],['B','F'],['F','C','G','I'],['C','G','I','E'],['G','I','E','D'],
    ['I','E','D','H'],['E','D','H'],['D','H'],['H'],[]
  ];

  var GX = 170, GY = 90, CW = 46, CH = 28;
  var VY = GY + 9*CH + 26, DIVY = GY + 9*CH + 12;
  var QY = VY + CH + 20;
  var step = 0, timer = null, raf = null, fromStep = 0, t = 1;

  function visitedAt(s) { var set = {}; for (var i = 1; i <= s; i++) set[V.indexOf(ORDER[i-1])] = true; return set; }

  function draw(s) {
    ctx.clearRect(0, 0, canvas.width, canvas.height);
    var vis = visitedAt(s), row = s > 0 ? V.indexOf(ORDER[s-1]) : -1;
    ctx.textAlign = 'center'; ctx.textBaseline = 'middle'; ctx.font = '12px sans-serif';
    for (var j = 0; j < 9; j++) { ctx.fillStyle = j === row ? '#e8590c' : '#1f2328'; ctx.fillText(V[j], GX + j*CW + CW/2, GY - 14); }
    for (var i = 0; i < 9; i++) { ctx.fillStyle = i === row ? '#e8590c' : '#1f2328'; ctx.textAlign = 'right'; ctx.fillText(V[i], GX - 10, GY + i*CH + CH/2); ctx.textAlign = 'center'; }
    for (var r = 0; r < 9; r++) for (var c = 0; c < 9; c++) {
      var x = GX + c*CW, y = GY + r*CH;
      ctx.fillStyle = r === row ? '#fff3d6' : '#ffffff';
      ctx.fillRect(x, y, CW, CH);
      ctx.strokeStyle = '#cfd5df'; ctx.lineWidth = 1; ctx.strokeRect(x, y, CW, CH);
      ctx.fillStyle = '#1f2328'; ctx.fillText(M[r][c] ? '1' : '0', x + CW/2, y + CH/2 + 1);
    }
    ctx.strokeStyle = '#2f3237'; ctx.lineWidth = 3;
    ctx.beginPath(); ctx.moveTo(GX - 50, DIVY); ctx.lineTo(GX + 9*CW, DIVY); ctx.stroke();

    ctx.textAlign = 'left'; ctx.fillStyle = '#6b7280'; ctx.font = '12px sans-serif';
    ctx.fillText('Visited', GX - 50, VY + CH/2);
    ctx.textAlign = 'center';
    for (var k = 0; k < 9; k++) {
      var vx = GX + k*CW;
      ctx.fillStyle = vis[k] ? '#ffe8cc' : '#ffffff';
      ctx.fillRect(vx, VY, CW, CH);
      ctx.strokeStyle = '#cfd5df'; ctx.strokeRect(vx, VY, CW, CH);
      ctx.fillStyle = '#1f2328'; ctx.fillText(vis[k] ? '1' : '0', vx + CW/2, VY + CH/2 + 1);
    }

    var q = QUEUE[s] || [];
    var qw = 50, gap = 6, total = q.length*qw + Math.max(0, q.length-1)*gap;
    var qx = (canvas.width - total)/2, qy = QY;
    ctx.textAlign = 'left'; ctx.fillStyle = '#6b7280';
    ctx.fillText('队列', qx - 54, qy + 17);
    for (var t2 = 0; t2 < q.length; t2++) {
      var xx = qx + t2*(qw+gap);
      ctx.fillStyle = '#ffffff'; ctx.strokeStyle = '#c9cfd8';
      ctx.beginPath(); ctx.rect(xx, qy, qw, 34); ctx.fill(); ctx.stroke();
      ctx.fillStyle = '#1f2328'; ctx.textAlign = 'center'; ctx.fillText(q[t2], xx + qw/2, qy + 17);
    }
    ctx.textAlign = 'left'; ctx.fillStyle = '#5b6470';
    var msg = '初始：visited 全为 0，队列空，从 A 开始。';
    if (s > 0) msg = '出队 ' + ORDER[s-1] + '：把该行中 arc=1 且未访问的顶点入队，并标记 visited。';
    ctx.fillText(msg, 8, canvas.height - 14);
    ctx.textAlign = 'left';
  }

  function paint() { ctx.clearRect(0, 0, canvas.width, canvas.height); draw(step); }
  function go(next) {
    if (next < 0 || next > ORDER.length || next === step) return;
    step = next; paint();
    readout.textContent = (step + 1) + ' / ' + (ORDER.length + 1);
    prevBtn.style.opacity = step === 0 ? '0.45' : '1';
    nextBtn.style.opacity = step === ORDER.length ? '0.45' : '1';
  }
  function stopPlay() { if (timer) { clearInterval(timer); timer = null; } playBtn.innerHTML = '&#9654;'; }
  function startPlay() {
    stopPlay(); if (step >= ORDER.length) go(0);
    playBtn.innerHTML = '&#10074;&#10074;';
    timer = setInterval(function () { if (step >= ORDER.length) { stopPlay(); return; } go(step + 1); }, 1800);
  }
  prevBtn.addEventListener('click', function () { stopPlay(); go(step - 1); });
  nextBtn.addEventListener('click', function () { stopPlay(); go(step + 1); });
  playBtn.addEventListener('click', function () { if (timer) stopPlay(); else startPlay(); });

  readout.textContent = '1 / ' + (ORDER.length + 1);
  prevBtn.style.opacity = '0.45';
  paint();
})();
</script>
```

## 2）代码

```cpp
#include <iostream>
#include <queue>
using namespace std;

#define MAXSIZE 100

typedef char VertexType;
typedef int EdgeType;

typedef struct Matrix_Graph
{
	VertexType vertex[MAXSIZE];
	EdgeType arc[MAXSIZE][MAXSIZE];
	int vertex_num;
	int edge_num;
} Matrix_Graph;

bool visited[MAXSIZE];

void CreateGraph(Matrix_Graph* G)
{
	G->vertex_num = 9;
	G->edge_num = 15;

	/* 顶点 A~I */
	char alphabet[] = "ABCDEFGHI";
	for (int i = 0; alphabet[i] != '\0'; i++)
		G->vertex[i] = alphabet[i];

	/* 邻接矩阵清零 */
	for (int i = 0; i < G->vertex_num; i++)
		for (int j = 0; j < G->vertex_num; j++)
			G->arc[i][j] = 0;

	/* 无向图，先填上三角 */
	G->arc[0][1] = 1;  G->arc[0][5] = 1; /* A-B A-F */
	G->arc[1][2] = 1;  G->arc[1][6] = 1;
    G->arc[1][8] = 1;  /* B-C B-G B-I */
	G->arc[2][3] = 1;  G->arc[2][8] = 1; /* C-D C-I */
	G->arc[3][4] = 1;  G->arc[3][6] = 1;  
	G->arc[3][7] = 1;  G->arc[3][8] = 1; /* D-E D-G D-H D-I */
	G->arc[4][5] = 1;  G->arc[4][7] = 1; /* E-F E-H */
	G->arc[5][6] = 1;  G->arc[6][7] = 1; /* F-G G-H */

	/* 对称到下三角 */
	for (int i = 0; i < G->vertex_num; i++)
		for (int j = i + 1; j < G->vertex_num; j++)
			G->arc[j][i] = G->arc[i][j];
}

/* BFS：从顶点 start 开始 */
void BFS(Matrix_Graph* G, int start)
{
	queue<int> q;           /* STL 队列 */

	visited[start] = true;
	cout << G->vertex[start] << " ";
	q.push(start);          /* 起点入队 */

	while (!q.empty())
	{
		int v = q.front();  /* 取队首 */
		q.pop();            /* 出队 */

		for (int j = 0; j < G->vertex_num; j++)
		{
			if (G->arc[v][j] == 1 && !visited[j])
			{
				visited[j] = true;
				cout << G->vertex[j] << " ";
				q.push(j);      /* 访问后入队 */
			}
		}
	}
	cout << endl;
}

int main()
{
	Matrix_Graph G;
	CreateGraph(&G);

	for (int i = 0; i < G.vertex_num; i++)
		visited[i] = false;

	BFS(&G, 0);  /* 输出 A B F C G I E D H */

	return 0;
}
```
