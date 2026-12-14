==🔵队列== 是一种先进先出（First In First Out, FIFO）的线性表。

它只允许在表的一端进行插入，而在另一端删除元素。
在队列中，允许插入的一端称为 **队尾**（rear），允许删除的一端则称为 **队头**（front）。

假设队列为 $q=(a_1,a_2,\dots,a_n)$，那么，$a_1$ 就是队头元素，$a_n$ 就是队尾元素。
队列中的元素是按照 $a_1,a_2,\dots,a_n$ 的顺序进入的，退出队列也只能按照这个次序依次退出，也就是说，只有在 $a_1,a_2,\dots,a_{n-1}$ 都离开队列之后，$a_n$ 才能退出队列。

## 动画

```viz
<div class="stage" style="height:300px;background:#fbfbfd;border:1px solid #e3e7ef">
  <canvas id="qu-canvas"></canvas>
  <div style="position:absolute;left:0;right:0;bottom:10px;display:flex;align-items:center;justify-content:center;gap:14px">
    <button id="qu-prev" type="button" aria-label="上一步" style="width:38px;height:38px;border-radius:50%;border:0;background:#b9bec7;color:#fff;font-size:14px;line-height:1;cursor:pointer;padding:0">&#9198;</button>
    <button id="qu-play" type="button" aria-label="播放" style="width:38px;height:38px;border-radius:50%;border:0;background:#b9bec7;color:#fff;font-size:14px;line-height:1;cursor:pointer;padding:0">&#9654;</button>
    <button id="qu-next" type="button" aria-label="下一步" style="width:38px;height:38px;border-radius:50%;border:0;background:#b9bec7;color:#fff;font-size:14px;line-height:1;cursor:pointer;padding:0">&#9197;</button>
    <span id="qu-readout" style="font-size:12px;color:#7a828f;margin-left:4px">0 / 6</span>
  </div>
</div>
<p class="caption" id="qu-caption"></p>
<script>
(() => {
  const FONT = getComputedStyle(document.body).fontFamily || 'sans-serif';
  const C = { line: '#2f3237', text: '#1f2328', sub: '#6b7280',
              rear: '#f5a623', front: '#3b82f6', cell: '#eaf4fb' };
  const G = { W: 780, H: 300, x0: 110, slot: 94, w: 84, h: 48, y: 130, n: 5 };
  const VALS = [10, 20, 30, 40];

  const STEPS = [
    { in: [], front: -1, rear: -1 },
    { in: [10], front: 0, rear: 0 },
    { in: [10, 20], front: 0, rear: 1 },
    { in: [10, 20, 30], front: 0, rear: 2 },
    { in: [20, 30], front: 1, rear: 2 },
    { in: [20, 30, 40], front: 1, rear: 3 },
    { in: [30, 40], front: 2, rear: 3 }
  ];
  const tips = [
    '空队列：front = rear = -1，没有元素可以出队。',
    'enqueue(10)：10 从队尾进入，front = rear = 0。',
    'enqueue(20)：20 排到 10 后面，rear = 1。',
    'enqueue(30)：三十进入队尾，rear = 2，队列为 10, 20, 30。',
    'dequeue()：队头 10 出队，front = 1，20 成为新的队头。',
    'enqueue(40)：40 从队尾进入，rear = 3，队列为 20, 30, 40。',
    'dequeue()：队头 20 出队，front = 2。仍然是先入先出（FIFO）。'
  ];

  const caption = document.getElementById('qu-caption');
  const readout = document.getElementById('qu-readout');
  const prevBtn = document.getElementById('qu-prev');
  const nextBtn = document.getElementById('qu-next');
  const playBtn = document.getElementById('qu-play');
  const scene = prism.canvas('#qu-canvas');

  let step = 0;
  let playing = false, timer = null, loop;
  const st = {};
  VALS.forEach(function (v) { st[v] = { a: 0, y: G.y - 44 }; });

  function slotX(i) { return G.x0 + i * G.slot; }

  function roundRect(c, x, y, w, h, r) {
    c.beginPath();
    c.moveTo(x + r, y);
    c.arcTo(x + w, y, x + w, y + h, r);
    c.arcTo(x + w, y + h, x, y + h, r);
    c.arcTo(x, y + h, x, y, r);
    c.arcTo(x, y, x + w, y, r);
    c.closePath();
  }

  function arrowDown(c, x, y1, y2) {
    c.strokeStyle = C.rear; c.lineWidth = 2;
    c.beginPath(); c.moveTo(x, y1); c.lineTo(x, y2 - 8); c.stroke();
    c.beginPath(); c.moveTo(x, y2); c.lineTo(x - 5, y2 - 9); c.lineTo(x + 5, y2 - 9);
    c.closePath(); c.fillStyle = C.rear; c.fill();
  }

  function arrowUp(c, x, y1, y2) {
    c.strokeStyle = C.front; c.lineWidth = 2;
    c.beginPath(); c.moveTo(x, y1); c.lineTo(x, y2 + 8); c.stroke();
    c.beginPath(); c.moveTo(x, y2); c.lineTo(x - 5, y2 + 9); c.lineTo(x + 5, y2 + 9);
    c.closePath(); c.fillStyle = C.front; c.fill();
  }

  function draw() {
    const w = scene.width;
    const c = scene.ctx;
    c.clearRect(0, 0, w, scene.height);

    const s = Math.min(1, w / G.W);
    c.save();
    c.translate((w - G.W * s) / 2, (scene.height - G.H * s) / 2);
    c.scale(s, s);

    // 空位
    for (let i = 0; i < G.n; i++) {
      c.setLineDash([5, 4]);
      c.strokeStyle = '#cfd6e0';
      c.lineWidth = 1.2;
      roundRect(c, slotX(i), G.y, G.w, G.h, 8);
      c.stroke();
      c.setLineDash([]);
    }

    // 元素
    const S = STEPS[step];
    VALS.forEach(function (v, i) {
      const o = st[v];
      if (o.a < 0.02) return;
      c.save();
      c.globalAlpha = o.a;
      c.fillStyle = C.cell;
      roundRect(c, slotX(i), o.y, G.w, G.h, 8);
      c.fill();
      c.strokeStyle = C.line;
      c.lineWidth = 1.4;
      c.stroke();
      c.fillStyle = C.text;
      c.font = `600 17px ${FONT}`;
      c.textAlign = 'center';
      c.textBaseline = 'middle';
      c.fillText(String(v), slotX(i) + G.w / 2, o.y + G.h / 2 + 1);
      c.restore();
    });

    if (S.front < 0) {
      c.fillStyle = C.sub;
      c.font = `600 13px ${FONT}`;
      c.textAlign = 'center';
      c.fillText('front = rear = -1（空队列）', G.W / 2, G.y - 26);
    } else {
      const fx = slotX(S.front) + G.w / 2;
      const rx = slotX(S.rear) + G.w / 2;
      arrowDown(c, rx, 62, G.y - 6);
      c.fillStyle = C.rear;
      c.font = `600 12px ${FONT}`;
      c.textAlign = 'center';
      c.fillText('rear', rx, 50);
      arrowUp(c, fx, 232, G.y + G.h + 6);
      c.fillStyle = C.front;
      c.fillText('front', fx, 254);
    }

    c.restore();
  }

  function frame(dt) {
    const tt = Math.min(1, dt * 8);
    let done = true;
    const S = STEPS[step];
    VALS.forEach(function (v) {
      const present = S.in.indexOf(v) >= 0;
      const ta = present ? 1 : 0;
      const ty = present ? G.y : G.y - 44;
      const o = st[v];
      o.a += (ta - o.a) * tt;
      o.y += (ty - o.y) * tt;
      if (Math.abs(ta - o.a) > 0.01 || Math.abs(ty - o.y) > 0.4) done = false;
    });
    draw();
    if (done) loop.pause();
  }

  loop = prism.animate(frame, { autoplay: false });
  scene.onResize(function () { draw(); });

  function stopPlay() {
    if (timer) { clearInterval(timer); timer = null; }
    playing = false;
    playBtn.innerHTML = '&#9654;';
    playBtn.setAttribute('aria-label', '播放');
  }

  function startPlay() {
    if (step >= 6) setStep(0);
    stopPlay();
    playing = true;
    playBtn.innerHTML = '&#9208;';
    playBtn.setAttribute('aria-label', '暂停');
    timer = setInterval(function () {
      if (step >= 6) { stopPlay(); return; }
      setStep(step + 1, true);
    }, 1500);
  }

  function setStep(s, auto) {
    if (!auto) stopPlay();
    step = Math.max(0, Math.min(6, s));
    readout.textContent = `${step} / 6`;
    caption.textContent = tips[step];
    prevBtn.style.opacity = step === 0 ? '0.45' : '1';
    nextBtn.style.opacity = step === 6 ? '0.45' : '1';
    if (prism.reducedMotion) {
      const S = STEPS[step];
      VALS.forEach(function (v) {
        const present = S.in.indexOf(v) >= 0;
        st[v].a = present ? 1 : 0;
        st[v].y = present ? G.y : G.y - 44;
      });
      draw();
    } else {
      loop.play();
      loop.redraw();
    }
    prism.resize();
  }

  prevBtn.addEventListener('click', function () { setStep(step - 1); });
  nextBtn.addEventListener('click', function () { setStep(step + 1); });
  playBtn.addEventListener('click', function () { if (playing) stopPlay(); else startPlay(); });

  setStep(0);
})();
</script>
```
