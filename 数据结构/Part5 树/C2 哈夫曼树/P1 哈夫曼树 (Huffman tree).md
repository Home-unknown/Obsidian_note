# 一. 基本概念
**路径**：从树中一个结点到另一个结点之间的分支构成这两个结点之间的路径
**路径长度**：路径上的分支数目
**树的路径长度**：从树根到每一个结点的路径长度之和

**结点的权**：在实际应用中，给树中的结点赋予代表某种含义的数值
**结点的带权路径长度**：从该结点到树根之间的路径长度与该结点权的乘积
**树的带权路径长度 (WPL)**：树中所有结点的带权路径长度之和

带权路径长度 WPL 最小的二叉树称为 **哈夫曼树**。

>情景： 成绩排序

![[判定树.png|420]]

WPL = 5  \* 1 + 15 \* 2 + 40 \* 3 + 30 \* 4 + 10 \* 4 = 315

# 二. 构造哈夫曼树
1、先把有权值的叶子结点按照从小到大的顺序排列成一个有序序列
2、取两个最小权值的结点作为一个新结点 $N_1$ 的子结点
3、将结点 $N_1$ 替换刚刚取出的两个结点，并加入到有序序列中

## 动画

```viz
<div class="stage" style="height:400px;background:#fbfbfd;border:1px solid #e3e7ef">
  <canvas id="hf-canvas" width="1000" height="620" style="display:block;width:100%;max-width:860px;margin:0 auto;height:auto"></canvas>
  <div style="position:absolute;left:0;right:0;bottom:8px;display:flex;align-items:center;justify-content:center;gap:14px">
    <button id="hf-prev" type="button" aria-label="上一步" style="width:38px;height:38px;border-radius:50%;border:0;background:#b9bec7;color:#fff;font-size:14px;line-height:1;cursor:pointer;padding:0">&#9198;</button>
    <button id="hf-play" type="button" aria-label="播放" style="width:38px;height:38px;border-radius:50%;border:0;background:#b9bec7;color:#fff;font-size:14px;line-height:1;cursor:pointer;padding:0">&#9654;</button>
    <button id="hf-next" type="button" aria-label="下一步" style="width:38px;height:38px;border-radius:50%;border:0;background:#b9bec7;color:#fff;font-size:14px;line-height:1;cursor:pointer;padding:0">&#9197;</button>
    <span id="hf-readout" style="font-size:12px;color:#7a828f;margin-left:4px">0 / 7</span>
  </div>
</div>
<p class="caption" id="hf-caption"></p>
<script>
(() => {
  const FONT = getComputedStyle(document.body).fontFamily || 'sans-serif';
  const C = { line: '#2f3237', text: '#1f2328', sub: '#6b7280', edge: '#8b93a7',
              hot: '#fde7c8', hotLine: '#e8890c', red: '#c2410c' };
  const LEAF = {
    L0: { label: '不及格', w: 5 }, L1: { label: '中等', w: 40 }, L2: { label: '及格', w: 15 },
    L3: { label: '良好', w: 30 }, L4: { label: '优秀', w: 10 }
  };
  const NODE = { N1: { label: 'N1', w: 15 }, N2: { label: 'N2', w: 30 }, N3: { label: 'N3', w: 60 }, N4: { label: 'N4', w: 100 } };
  const POS = {
    L0: [120, 530], L4: [300, 530], N1: [210, 448], L2: [400, 448],
    N2: [290, 366], L3: [510, 366], N3: [380, 284], L1: [640, 284], N4: [470, 202]
  };
  const KIDS = { N1: ['L0', 'L4'], N2: ['N1', 'L2'], N3: ['N2', 'L3'], N4: ['N3', 'L1'] };
  const ON = { N1: 2, N2: 4, N3: 6, N4: 7 };
  const LEAF_ON = { L0: 2, L4: 2, L2: 4, L3: 6, L1: 7 };
  const SEQ = [
    ['L0', 'L2', 'L1', 'L3', 'L4'],
    ['L0', 'L4', 'L2', 'L3', 'L1'],
    ['L2', 'L3', 'L1'],
    ['N1', 'L2', 'L3', 'L1'],
    ['L3', 'L1'],
    ['N2', 'L3', 'L1'],
    ['L1'],
    []
  ];
  const NEW = [null, null, 'N1', null, 'N2', null, 'N3', 'N4'];
  const tips = [
    '原始顺序：不及格 5、及格 15、中等 40、良好 30、优秀 10。',
    '按权值从小到大排序：5、10、15、30、40。',
    '取最小的 5 和 10，合并成新结点 N1 = 15。',
    '把 N1 放回序列，保持有序：N1(15)、及格(15)、良好(30)、中等(40)。',
    '取最小的 15 和 15，合并成 N2 = 30。',
    '把 N2 放回序列：N2(30)、良好(30)、中等(40)。',
    '取 30 和 30，合并成 N3 = 60。',
    '最后 40 和 60 合并成根 100。WPL = 5×3 + 10×3 + 15×2 + 30×2 + 40×1 = 175。'
  ];

  const canvas = document.getElementById('hf-canvas');
  const ctx = canvas.getContext('2d');
  const caption = document.getElementById('hf-caption');
  const readout = document.getElementById('hf-readout');
  const prevBtn = document.getElementById('hf-prev');
  const nextBtn = document.getElementById('hf-next');
  const playBtn = document.getElementById('hf-play');

  let step = 0, prev = 0, timer = null, playing = false, raf = null;

  function roundRect(c, x, y, w, h, r) {
    c.beginPath();
    c.moveTo(x + r, y);
    c.arcTo(x + w, y, x + w, y + h, r);
    c.arcTo(x + w, y + h, x, y + h, r);
    c.arcTo(x, y + h, x, y, r);
    c.arcTo(x, y, x + w, y, r);
    c.closePath();
  }

  function info(id) { return NODE[id] || LEAF[id]; }

  function drawBox(c, cx, cy, label, weight, hot, alpha, bw, scale) {
    const w = bw || 132, h = 44;
    c.save();
    c.globalAlpha = alpha === undefined ? 1 : alpha;
    if (scale && scale !== 1) { c.translate(cx, cy); c.scale(scale, scale); cx = 0; cy = 0; }
    c.fillStyle = hot ? C.hot : '#ffffff';
    roundRect(c, cx - w / 2, cy - h / 2, w, h, 9);
    c.fill();
    c.strokeStyle = hot ? C.hotLine : C.line;
    c.lineWidth = hot ? 2.2 : 1.5;
    c.stroke();
    c.textAlign = 'center';
    c.textBaseline = 'middle';
    c.fillStyle = C.text;
    c.font = `600 15px ${FONT}`;
    c.fillText(label, cx, cy + 1);
    c.fillStyle = C.red;
    c.font = `600 13px ${FONT}`;
    c.fillText(String(weight), cx, cy + h / 2 + 18);
    c.restore();
  }

  function act(s) {
    const m = {};
    Object.keys(LEAF_ON).forEach(function (k) { m[k] = s >= LEAF_ON[k]; });
    Object.keys(ON).forEach(function (k) { m[k] = s >= ON[k]; });
    return m;
  }

  function seqLayout(list) {
    const bw = 140, gap = 20;
    const total = list.length * bw + Math.max(0, list.length - 1) * gap;
    const map = {};
    list.forEach(function (id, i) { map[id] = 500 - total / 2 + bw / 2 + i * (bw + gap); });
    return map;
  }

  function draw(a) {
    const c = ctx;
    c.clearRect(0, 0, canvas.width, canvas.height);

    const cur = act(step), before = act(prev);

    // 树边
    Object.keys(KIDS).forEach(function (n) {
      const inC = cur[n], inP = before[n];
      if (!inC && !inP) return;
      const p = inC && inP ? 1 : (inC ? a : 1 - a);
      const alpha = inC && inP ? 1 : (inC ? a : 1 - a);
      const A = POS[n];
      c.save();
      c.globalAlpha = alpha;
      c.strokeStyle = C.edge;
      c.lineWidth = 1.4;
      KIDS[n].forEach(function (k) {
        const B = POS[k];
        c.beginPath();
        c.moveTo(A[0], A[1] + 22);
        c.lineTo(A[0] + (B[0] - A[0]) * p, A[1] + 22 + (B[1] - 22 - (A[1] + 22)) * p);
        c.stroke();
      });
      c.restore();
    });

    // 树结点
    Object.keys(POS).forEach(function (id) {
      const inC = cur[id], inP = before[id];
      if (!inC && !inP) return;
      const alpha = inC && inP ? 1 : (inC ? a : 1 - a);
      const sc = inC && !inP ? 0.88 + 0.12 * a : 1;
      const d = info(id);
      drawBox(c, POS[id][0], POS[id][1], d.label, d.w, false, alpha, 130, sc);
    });

    // 上方序列
    const lp = seqLayout(SEQ[prev]), lc = seqLayout(SEQ[step]);
    const ids = Object.keys(Object.assign({}, lp, lc));
    ids.forEach(function (id) {
      const inC = lc[id] !== undefined, inP = lp[id] !== undefined;
      if (!inC && !inP) return;
      const x = inC && inP ? lp[id] + (lc[id] - lp[id]) * a : (inC ? lc[id] : lp[id]);
      const alpha = inC && inP ? 1 : (inC ? a : 1 - a);
      const sc = inC && !inP ? 0.9 + 0.1 * a : 1;
      const d = info(id);
      drawBox(c, x, 62, d.label, d.w, id === NEW[step], alpha, 140, sc);
    });
  }

  function animateTo(s) {
    prev = step;
    step = s;
    readout.textContent = `${step} / 7`;
    caption.textContent = tips[step];
    prevBtn.style.opacity = step === 0 ? '0.45' : '1';
    nextBtn.style.opacity = step === 7 ? '0.45' : '1';

    if (raf) cancelAnimationFrame(raf);
    if (window.matchMedia && window.matchMedia('(prefers-reduced-motion: reduce)').matches) {
      draw(1);
      return;
    }
    const t0 = performance.now();
    const dur = 450;
    function tick(now) {
      const a = Math.min(1, (now - t0) / dur);
      draw(a);
      if (a < 1) raf = requestAnimationFrame(tick);
    }
    raf = requestAnimationFrame(tick);
  }

  function stopPlay() {
    if (timer) { clearInterval(timer); timer = null; }
    playing = false;
    playBtn.innerHTML = '&#9654;';
  }

  function startPlay() {
    if (step >= 7) { prev = 0; step = 0; draw(1); }
    stopPlay();
    playing = true;
    playBtn.innerHTML = '&#9208;';
    timer = setInterval(function () {
      if (step >= 7) { stopPlay(); return; }
      animateTo(step + 1);
    }, 1700);
  }

  prevBtn.addEventListener('click', function () { stopPlay(); animateTo(Math.max(0, step - 1)); });
  nextBtn.addEventListener('click', function () { stopPlay(); animateTo(Math.min(7, step + 1)); });
  playBtn.addEventListener('click', function () { if (playing) stopPlay(); else startPlay(); });

  draw(1);
})();
</script>
```



