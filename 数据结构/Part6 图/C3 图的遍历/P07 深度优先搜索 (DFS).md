**Depth-First Search**
## 1）动画
### 动画1

> 类似 树 的 先序遍历
```viz
<div class="stage" style="height:330px;background:#fbfbfd;border:1px solid #e3e7ef">
  <canvas id="dfs-canvas" width="820" height="400" style="display:block;width:100%;max-width:820px;margin:0 auto;height:auto"></canvas>
  <div style="position:absolute;left:0;right:0;bottom:8px;display:flex;align-items:center;justify-content:center;gap:10px">
    <button id="dfs-prev" type="button" aria-label="上一步" style="width:34px;height:34px;border-radius:50%;border:0;background:#b9bec7;color:#fff;font-size:12px;line-height:1;cursor:pointer;padding:0">&#9198;</button>
    <button id="dfs-play" type="button" aria-label="播放" style="width:34px;height:34px;border-radius:50%;border:0;background:#b9bec7;color:#fff;font-size:12px;line-height:1;cursor:pointer;padding:0">&#9654;</button>
    <button id="dfs-next" type="button" aria-label="下一步" style="width:34px;height:34px;border-radius:50%;border:0;background:#b9bec7;color:#fff;font-size:12px;line-height:1;cursor:pointer;padding:0">&#9197;</button>
    <span id="dfs-readout" style="font-size:12px;color:#7a828f;margin-left:2px">1 / 15</span>
  </div>
</div>
<p class="caption" id="dfs-caption" style="margin-top:8px;color:#5b6470;font-size:13px"></p>
<script>
(function () {
  const canvas = document.getElementById('dfs-canvas');
  const ctx = canvas.getContext('2d');
  const readout = document.getElementById('dfs-readout');
  const caption = document.getElementById('dfs-caption');
  const prevBtn = document.getElementById('dfs-prev');
  const playBtn = document.getElementById('dfs-play');
  const nextBtn = document.getElementById('dfs-next');

  const P = {
    A: [400, 40], B: [230, 130], C: [400, 130], D: [600, 130],
    E: [120, 240], F: [250, 240],
    G: [320, 240], H: [430, 240], I: [540, 240],
    J: [280, 350], K: [370, 350],
    L: [650, 240], M: [610, 350], N: [700, 350]
  };
  const EDGES = [
    ['A','B'],['A','C'],['A','D'],
    ['B','E'],['B','F'],
    ['C','G'],['C','H'],['C','I'],
    ['G','J'],['G','K'],
    ['D','L'],['L','M'],['L','N']
  ];
  const ORDER = ['A','B','E','F','C','G','J','K','H','I','D','L','M','N'];

  const C = { line: '#2f3237', node: '#ffffff', black: '#1f2328', red: '#e63946', text: '#1f2328', sub: '#6b7280' };
  const R = 17;
  const STEPS = ORDER.length + 1;
  const DUR = 380, HOLD = 1100;

  let step = 0;
  let fromStep = 0;
  let t = 1;
  let raf = null;
  let timer = null;

  function visitedAt(s) { return new Set(ORDER.slice(0, Math.max(0, s - 1))); }
  function colorAt(name, s) {
    const cur = s >= 1 ? ORDER[s - 1] : null;
    if (name === cur) return C.black;
    if (visitedAt(s).has(name)) return C.red;
    return C.node;
  }
  function hotAt(u, v, s) {
    const vis = visitedAt(s);
    return vis.has(u) && vis.has(v);
  }
  function hex2rgb(h) { return [parseInt(h.slice(1,3),16), parseInt(h.slice(3,5),16), parseInt(h.slice(5,7),16)]; }
  function lerpColor(a, b, k) {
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

    for (const [u, v] of EDGES) {
      const h0 = hotAt(u, v, s0), h1 = hotAt(u, v, s1);
      const color = h0 === h1 ? (h1 ? C.red : C.line) : lerpColor(h1 ? C.line : C.red, h1 ? C.red : C.line, k);
      arrow(P[u][0], P[u][1], P[v][0], P[v][1], color, 1.5 + (h1 ? 0.5 : 0) * k);
    }

    for (const name in P) {
      const [x, y] = P[name];
      const c0 = colorAt(name, s0), c1 = colorAt(name, s1);
      const fill = (c0 === c1) ? c1 : lerpColor(c0, c1, k);
      ctx.beginPath(); ctx.arc(x, y, R, 0, Math.PI * 2);
      ctx.fillStyle = fill; ctx.fill();
      ctx.strokeStyle = C.line; ctx.lineWidth = 1.5; ctx.stroke();
      ctx.fillStyle = (c1 === C.node) ? C.text : '#ffffff';
      ctx.font = '13px sans-serif';
      ctx.textAlign = 'center'; ctx.textBaseline = 'middle';
      ctx.fillText(name, x, y + 1);
    }

    readout.textContent = (s1 + 1) + ' / ' + STEPS;

    if (s1 === 0) {
      caption.textContent = '准备从根结点 A 开始深度优先遍历。';
    } else {
      const seq = ORDER.slice(0, s1);
      caption.textContent = '访问顺序：' + seq.join(' → ') + (s1 < STEPS - 1 ? ' …' : '（完成）');
    }
  }

  function frame(ts) {
    if (!frame.start) frame.start = ts;
    const p = Math.min(1, (ts - frame.start) / DUR);
    t = p;
    paint();
    if (p < 1) {
      raf = requestAnimationFrame(frame);
    } else {
      t = 1; raf = null; frame.start = 0;
    }
  }

  function go(next) {
    if (next < 0 || next > STEPS - 1 || next === step) return;
    cancelAnimationFrame(raf);
    fromStep = step;
    step = next;
    t = 0;
    frame.start = 0;
    raf = requestAnimationFrame(frame);
  }

  function stopPlay() {
    if (timer) { clearInterval(timer); timer = null; }
    playBtn.innerHTML = '&#9654;';
  }

  function startPlay() {
    stopPlay();
    if (step >= STEPS - 1) go(0);
    playBtn.innerHTML = '&#10074;&#10074;';
    timer = setInterval(function () {
      if (step >= STEPS - 1) { stopPlay(); return; }
      go(step + 1);
    }, HOLD);
  }

  prevBtn.addEventListener('click', function () { stopPlay(); go(step - 1); });
  nextBtn.addEventListener('click', function () { stopPlay(); go(step + 1); });
  playBtn.addEventListener('click', function () {
    if (timer) stopPlay(); else startPlay();
  });

  paint();
})();
</script>
```



### 动画2

```viz
<div class="stage" style="height:300px;background:#fbfbfd;border:1px solid #e3e7ef">
  <canvas id="dg-canvas" width="760" height="400" style="display:block;width:100%;max-width:760px;margin:0 auto;height:auto"></canvas>
  <div style="position:absolute;left:0;right:0;bottom:8px;display:flex;align-items:center;justify-content:center;gap:10px">
    <button id="dg-prev" type="button" aria-label="上一步" style="width:34px;height:34px;border-radius:50%;border:0;background:#b9bec7;color:#fff;font-size:12px;line-height:1;cursor:pointer;padding:0">&#9198;</button>
    <button id="dg-play" type="button" aria-label="播放" style="width:34px;height:34px;border-radius:50%;border:0;background:#b9bec7;color:#fff;font-size:12px;line-height:1;cursor:pointer;padding:0">&#9654;</button>
    <button id="dg-next" type="button" aria-label="下一步" style="width:34px;height:34px;border-radius:50%;border:0;background:#b9bec7;color:#fff;font-size:12px;line-height:1;cursor:pointer;padding:0">&#9197;</button>
    <span id="dg-readout" style="font-size:12px;color:#7a828f;margin-left:2px">1 / 10</span>
  </div>
</div>
<script>
(function () {
  var canvas = document.getElementById('dg-canvas');
  var ctx = canvas.getContext('2d');
  var readout = document.getElementById('dg-readout');
  var prevBtn = document.getElementById('dg-prev');
  var playBtn = document.getElementById('dg-play');
  var nextBtn = document.getElementById('dg-next');

  var P = { A: [250, 55], B: [95, 140], C: [70, 290], I: [160, 250], D: [345, 290], E: [450, 240], F: [430, 70], G: [300, 155], H: [395, 190] };
  var EDGES = [['A','B'],['A','F'],['B','C'],['B','I'],['B','G'],['C','I'],['C','D'],['D','I'],['D','G'],['D','H'],['D','E'],['E','H'],['E','F'],['F','G'],['G','H']];
  var ORDER = ['A','B','C','D','E','F','G','H','I'];
  var PARENT = { B: 'A', C: 'B', D: 'C', E: 'D', F: 'E', G: 'F', H: 'G', I: 'B' };
  var R = 17;
  var STEPS = ORDER.length + 1;
  var step = 0, timer = null;

  function isVisited(name, s) {
    for (var i = 0; i < s - 1; i++) if (ORDER[i] === name) return true;
    return false;
  }
  function seg(x1, y1, x2, y2, color, w) {
    var dx = x2 - x1, dy = y2 - y1;
    var len = Math.sqrt(dx * dx + dy * dy) || 1;
    var ux = dx / len, uy = dy / len;
    ctx.strokeStyle = color; ctx.lineWidth = w;
    ctx.beginPath();
    ctx.moveTo(x1 + ux * (R + 2), y1 + uy * (R + 2));
    ctx.lineTo(x2 - ux * (R + 2), y2 - uy * (R + 2));
    ctx.stroke();
  }

  function paint() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);

    for (var e = 0; e < EDGES.length; e++) {
      var u = EDGES[e][0], v = EDGES[e][1];
      var tree = (PARENT[v] === u || PARENT[u] === v);
      var hot = tree && isVisited(u, step) && isVisited(v, step);
      seg(P[u][0], P[u][1], P[v][0], P[v][1], hot ? '#e63946' : '#2f3237', hot ? 2.2 : 1.5);
    }

    for (var name in P) {
      var x = P[name][0], y = P[name][1];
      var cur = step >= 1 && ORDER[step - 1] === name;
      var vis = isVisited(name, step);
      ctx.beginPath(); ctx.arc(x, y, R, 0, Math.PI * 2);
      ctx.fillStyle = cur ? '#1f2328' : (vis ? '#e63946' : '#ffffff');
      ctx.fill();
      ctx.strokeStyle = '#2f3237'; ctx.lineWidth = 1.5; ctx.stroke();
      ctx.fillStyle = (cur || vis) ? '#ffffff' : '#1f2328';
      ctx.font = '13px sans-serif';
      ctx.textAlign = 'center'; ctx.textBaseline = 'middle';
      ctx.fillText(name, x, y + 1);
    }

    readout.textContent = (step + 1) + ' / ' + STEPS;
    prevBtn.style.opacity = step === 0 ? '0.45' : '1';
    nextBtn.style.opacity = step === STEPS - 1 ? '0.45' : '1';
  }

  function go(next) {
    if (next < 0 || next > STEPS - 1) return;
    step = next; paint();
  }
  function stopPlay() { if (timer) { clearInterval(timer); timer = null; } playBtn.innerHTML = '&#9654;'; }
  function startPlay() {
    stopPlay();
    if (step >= STEPS - 1) go(0);
    playBtn.innerHTML = '&#10074;&#10074;';
    timer = setInterval(function () {
      if (step >= STEPS - 1) { stopPlay(); return; }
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

### 动画3

```viz
<div class="stage" style="height:400px;background:#fbfbfd;border:1px solid #e3e7ef">
  <canvas id="mx-canvas" width="760" height="460" style="display:block;width:100%;max-width:760px;margin:0 auto;height:auto"></canvas>
  <div style="position:absolute;left:0;right:0;bottom:8px;display:flex;align-items:center;justify-content:center;gap:10px">
    <button id="mx-prev" type="button" aria-label="上一步" style="width:34px;height:34px;border-radius:50%;border:0;background:#b9bec7;color:#fff;font-size:12px;line-height:1;cursor:pointer;padding:0">&#9198;</button>
    <button id="mx-play" type="button" aria-label="播放" style="width:34px;height:34px;border-radius:50%;border:0;background:#b9bec7;color:#fff;font-size:12px;line-height:1;cursor:pointer;padding:0">&#9654;</button>
    <button id="mx-next" type="button" aria-label="下一步" style="width:34px;height:34px;border-radius:50%;border:0;background:#b9bec7;color:#fff;font-size:12px;line-height:1;cursor:pointer;padding:0">&#9197;</button>
    <span id="mx-readout" style="font-size:12px;color:#7a828f;margin-left:2px">1 / 1</span>
  </div>
</div>
<script>
(function () {
  var canvas = document.getElementById('mx-canvas');
  var ctx = canvas.getContext('2d');
  var readout = document.getElementById('mx-readout');
  var prevBtn = document.getElementById('mx-prev');
  var playBtn = document.getElementById('mx-play');
  var nextBtn = document.getElementById('mx-next');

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

  var GX = 170, GY = 96, CW = 46, CH = 30;
  var VY = GY + 9 * CH + 22;
  var DIVY = GY + 9 * CH + 10;

  var events = [], visited = [];
  function clone(a) { return a.slice(); }

  function addZeros(i, a, b) {
    events.push({ kind:'zeros', i:i, j0:a, j1:b, vis:clone(visited) });
  }
  function dfs(i) {
    visited[i] = 1;
    events.push({ kind:'visit', i:i, j:-1, vis:clone(visited) });
    if (i <= 1) {
      var j = 0;
      while (j < 9) {
        if (M[i][j] === 0) {
          var k = j;
          while (k < 9 && M[i][k] === 0) k++;
          addZeros(i, j, k - 1);
          j = k;
        } else {
          events.push({ kind:'one', i:i, j:j, vis:clone(visited) });
          if (visited[j] === 0) dfs(j);
          j++;
        }
      }
    } else {
      var nb = [];
      for (var q = 0; q < 9; q++) if (M[i][q] === 1 && visited[q] === 0) nb.push(q);
      events.push({ kind:'row', i:i, nb:nb.slice(), vis:clone(visited) });
      for (var w = 0; w < nb.length; w++) if (visited[nb[w]] === 0) dfs(nb[w]);
    }
    events.push({ kind:'done', i:i, j:-1, vis:clone(visited) });
  }
  for (var t = 0; t < 9; t++) visited[t] = 0;
  dfs(0);
  var STEPS = events.length + 1;

  var step = 0, timer = null, anim = null;

  function scene(s, alpha) {
    var e = s > 0 ? events[s - 1] : null;
    var vis = e ? e.vis : (function(){ var z=[]; for(var q=0;q<9;q++) z.push(0); return z; })();
    var row = e ? e.i : -1;
    var col = e ? e.j : -1;

    ctx.save();
    ctx.globalAlpha = alpha;
    ctx.textAlign = 'center'; ctx.textBaseline = 'middle'; ctx.font = '12px sans-serif';

    for (var j = 0; j < 9; j++) {
      ctx.fillStyle = (j === col) ? '#e8590c' : '#1f2328';
      ctx.fillText(V[j], GX + j * CW + CW / 2, GY - 16);
    }
    for (var i = 0; i < 9; i++) {
      ctx.fillStyle = (i === row) ? '#e8590c' : '#1f2328';
      ctx.textAlign = 'right'; ctx.fillText(V[i], GX - 12, GY + i * CH + CH / 2); ctx.textAlign = 'center';
    }

    for (var r = 0; r < 9; r++) {
      for (var c = 0; c < 9; c++) {
        var cx = GX + c * CW, cy = GY + r * CH;
        ctx.fillStyle = (r === row) ? '#fff3d6' : '#ffffff';
        ctx.fillRect(cx, cy, CW, CH);
        ctx.strokeStyle = '#cfd5df'; ctx.lineWidth = 1; ctx.strokeRect(cx, cy, CW, CH);
        ctx.fillStyle = '#1f2328';
        ctx.fillText(M[r][c] ? '1' : '0', cx + CW / 2, cy + CH / 2 + 1);
      }
    }
    if (e && e.kind === 'zeros') {
      ctx.strokeStyle = '#e8590c'; ctx.lineWidth = 2;
      ctx.strokeRect(GX + e.j0 * CW + 1, GY + e.i * CH + 1, (e.j1 - e.j0 + 1) * CW - 2, CH - 2);
    }
    if (e && e.kind === 'one') {
      ctx.strokeStyle = '#e8590c'; ctx.lineWidth = 2.5;
      ctx.strokeRect(GX + e.j * CW + 1, GY + e.i * CH + 1, CW - 2, CH - 2);
    }

    ctx.strokeStyle = '#2f3237'; ctx.lineWidth = 3;
    ctx.beginPath(); ctx.moveTo(GX - 56, DIVY); ctx.lineTo(GX + 9 * CW, DIVY); ctx.stroke();

    ctx.fillStyle = '#6b7280'; ctx.textAlign = 'left'; ctx.fillText('Visited', GX - 56, VY + CH / 2);
    ctx.textAlign = 'center';
    for (var k = 0; k < 9; k++) {
      var vx = GX + k * CW;
      ctx.fillStyle = vis[k] ? '#ffe8cc' : '#ffffff';
      ctx.fillRect(vx, VY, CW, CH);
      ctx.strokeStyle = '#cfd5df'; ctx.strokeRect(vx, VY, CW, CH);
      ctx.fillStyle = '#1f2328'; ctx.fillText(vis[k] ? '1' : '0', vx + CW / 2, VY + CH / 2 + 1);
    }

    ctx.textAlign = 'left'; ctx.fillStyle = '#5b6470'; ctx.font = '12px sans-serif';
    var msg = '初始：visited 全为 0，调用 DFS(A)。';
    if (e) {
      if (e.kind === 'visit') msg = 'DFS(' + V[e.i] + ')：visited[' + V[e.i] + '] 置 1，开始扫描第 ' + e.i + ' 行。';
      else if (e.kind === 'zeros') msg = '第 ' + e.i + ' 行，列 ' + e.j0 + (e.j1 > e.j0 ? '–' + e.j1 : '') + ' 全为 0，跳过。';
      else if (e.kind === 'one') msg = 'arc[' + V[e.i] + '][' + V[e.j] + '] = 1' + (e.vis[e.j] ? '，但 ' + V[e.j] + ' 已访问，跳过。' : ' 且 ' + V[e.j] + ' 未访问 → 递归 DFS(' + V[e.j] + ')。');
      else if (e.kind === 'row') msg = 'DFS(' + V[e.i] + ')：扫描第 ' + e.i + ' 行，' + (e.nb.length ? '发现未访问邻接点 ' + e.nb.map(function(n){return V[n];}).join('、') + '。' : '没有未访问邻接点。');
      else if (e.kind === 'done') msg = V[e.i] + ' 的邻接行扫描完，回溯。';
    }
    ctx.fillText(msg, GX - 56, GY - 46);
    ctx.restore();
  }

  function paint() { ctx.clearRect(0, 0, canvas.width, canvas.height); scene(step, 1); }

  function animateTo(next) {
    if (next < 0 || next > STEPS - 1) return;
    if (anim) { cancelAnimationFrame(anim); anim = null; }
    var from = step, t0 = Date.now(), dur = 600;
    step = next;
    readout.textContent = (step + 1) + ' / ' + STEPS;
    prevBtn.style.opacity = step === 0 ? '0.45' : '1';
    nextBtn.style.opacity = step === STEPS - 1 ? '0.45' : '1';
    function frame() {
      var t = Math.min(1, (Date.now() - t0) / dur);
      ctx.clearRect(0, 0, canvas.width, canvas.height);
      scene(from, 1 - t);
      scene(next, t);
      if (t < 1) anim = requestAnimationFrame(frame); else { anim = null; paint(); }
    }
    anim = requestAnimationFrame(frame);
  }

  function stopPlay() { if (timer) { clearInterval(timer); timer = null; } playBtn.innerHTML = '&#9654;'; }
  function startPlay() {
    stopPlay();
    if (step >= STEPS - 1) animateTo(0);
    playBtn.innerHTML = '&#10074;&#10074;';
    timer = setInterval(function () {
      if (step >= STEPS - 1) { stopPlay(); return; }
      animateTo(step + 1);
    }, 2000);
  }

  prevBtn.addEventListener('click', function () { stopPlay(); animateTo(step - 1); });
  nextBtn.addEventListener('click', function () { stopPlay(); animateTo(step + 1); });
  playBtn.addEventListener('click', function () { if (timer) stopPlay(); else startPlay(); });

  readout.textContent = '1 / ' + STEPS;
  prevBtn.style.opacity = '0.45';
  paint();
})();
</script>
```

## 2）代码
```cpp
#include <stdio.h>
typedef char VertexType;
typedef int EdgeType;
#define MAXSIZE 100

typedef struct Matrix_Graph
{
	VertexType vertex[MAXSIZE];
	EdgeType arc[MAXSIZE][MAXSIZE];
	int vertex_num;
	int edge_num;
} Matrix_Graph;

int visited[MAXSIZE];

void CreateGraph(Matrix_Graph* G)
{
	G->vertex_num = 9;
	G->edge_num = 15;

	/* 初始化顶点：A~I */
	char alphabet[] = "ABCDEFGHI";
	for (char* p = alphabet; *p != '\0'; p++)
		G->vertex[*p - 'A'] = *p;

	/* 初始化 arc 数组 */
	for(int i = 0; i < G->vertex_num; i++)
		for(int j = 0; j < G->vertex_num; j++)
			G->arc[i][j] = 0;

	/* A-B A-F */
	G->arc[0][1] = 1;   G->arc[0][5] = 1;
	/* B-C B-G B-I */
	G->arc[1][2] = 1;   G->arc[1][6] = 1;   G->arc[1][8] = 1;
	/* C-D C-I */
	G->arc[2][3] = 1;   G->arc[2][8] = 1;
	/* D-E D-G D-H D-I */
	G->arc[3][4] = 1;   G->arc[3][6] = 1;
	G->arc[3][7] = 1;   G->arc[3][8] = 1;
	/* E-F E-H */
	G->arc[4][5] = 1;   G->arc[4][7] = 1;
	/* F-G G-H */
	G->arc[5][6] = 1;   G->arc[6][7] = 1;

	/* 无向图：只填上三角，再对称到下三角 */
	for (int i = 0; i < G->vertex_num; i++)
		for (int j = i + 1; j < G->vertex_num; j++)
			G->arc[j][i] = G->arc[i][j];
}

void DFS(Matrix_Graph* G, int i)
{
	visited[i] = 1;
	printf("%c\n", G->vertex[i]);

	for (int j = 0; j < G->vertex_num; j++)
		if (G->arc[i][j] == 1 && visited[j] == 0)
			DFS(G, j);
}

int main(void)
{
	Matrix_Graph G;
	CreateGraph(&G);

	for (int i = 0; i < G.vertex_num; i++)
		visited[i] = 0;

	DFS(&G, 0);

	return 0;
}
```
