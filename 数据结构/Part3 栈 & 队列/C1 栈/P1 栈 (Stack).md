==🔵栈== 是限定仅在**表尾**进行插入或删除操作的线性表。

因此对栈来说，表尾端有其特殊含义，称为**栈顶**（top），相应地，表头端称为**栈底**（bottom）。不含元素的空表称为**空栈**。

假设 $S=(a_1,a_2,\dots,a_n)$，则称 $a_1$ 为栈底元素，$a_n$ 为栈顶元素。
栈中元素按 $a_1, a_2, \dots, a_n$ 的次序进栈，退栈的第一个元素应为栈顶元素。
换句话说，栈的修改是按照**后进先出**的原则进行的。

因此，栈又称为 **后进先出**（Last In First Out，LIFO）的线性表。

栈是限制插入和删除操作只能在一个位置进行的表，该位置是表的末端，叫做 **栈顶** (top)
对栈的基本操作有 **压栈** (Push) 和 **弹栈** (Pop)，前者相当于插入，后者则是删除最后插入的元素。

## 动画

```viz
<div class="stage" style="height:340px;background:#fbfbfd;border:1px solid #e3e7ef">
  <canvas id="st-canvas"></canvas>
  <div style="position:absolute;left:0;right:0;bottom:10px;display:flex;align-items:center;justify-content:center;gap:14px">
    <button id="st-prev" type="button" aria-label="上一步" style="width:38px;height:38px;border-radius:50%;border:0;background:#b9bec7;color:#fff;font-size:14px;line-height:1;cursor:pointer;padding:0">&#9198;</button>
    <button id="st-play" type="button" aria-label="播放" style="width:38px;height:38px;border-radius:50%;border:0;background:#b9bec7;color:#fff;font-size:14px;line-height:1;cursor:pointer;padding:0">&#9654;</button>
    <button id="st-next" type="button" aria-label="下一步" style="width:38px;height:38px;border-radius:50%;border:0;background:#b9bec7;color:#fff;font-size:14px;line-height:1;cursor:pointer;padding:0">&#9197;</button>
    <span id="st-readout" style="font-size:12px;color:#7a828f;margin-left:4px">0 / 4</span>
  </div>
</div>
<p class="caption" id="st-caption"></p>
<script>
(() => {
  const FONT = getComputedStyle(document.body).fontFamily || 'sans-serif';
  const C = { line: '#2f3237', text: '#1f2328', sub: '#6b7280',
              top: '#f5a623', cell: '#ffffff', hot: '#eaf4fb' };
  const G = { W: 780, H: 340, x: 320, w: 130, h: 44, baseY: 280 };
  const VALS = [10, 20, 30, 40];
  const N = 5;

  const tips = [
    '空栈：top = -1，栈里没有元素，不能出栈。',
    'push(10)：10 从栈顶压入，落在最底下，top = 0。',
    'push(20)：20 压到 10 上面，top = 1。',
    'push(30)：30 压到栈顶，top = 2。',
    'push(40)：top = 3。从栈底到栈顶是 10, 20, 30, 40，最后进的 40 最先出栈（LIFO）。'
  ];

  const caption = document.getElementById('st-caption');
  const readout = document.getElementById('st-readout');
  const prevBtn = document.getElementById('st-prev');
  const nextBtn = document.getElementById('st-next');
  const playBtn = document.getElementById('st-play');
  const scene = prism.canvas('#st-canvas');

  let step = 0;
  let playing = false, timer = null, loop;
  const y = {};       // 每个元素当前的 y（用来做下落动画）
  const ty = {};      // 目标 y

  function slotTop(i) { return G.baseY - G.h * (i + 1); }
  for (let i = 0; i < VALS.length; i++) { y[i] = slotTop(i) - 70; ty[i] = slotTop(i) - 70; }

  function roundRect(c, x, yy, w, h, r) {
    c.beginPath();
    c.moveTo(x + r, yy);
    c.arcTo(x + w, yy, x + w, yy + h, r);
    c.arcTo(x + w, yy + h, x, yy + h, r);
    c.arcTo(x, yy + h, x, yy, r);
    c.arcTo(x, yy, x + w, yy, r);
    c.closePath();
  }

  function arrowLeft(c, x, y1, x2) {
    c.strokeStyle = C.top;
    c.lineWidth = 2;
    c.beginPath(); c.moveTo(x, y1); c.lineTo(x2 + 8, y1); c.stroke();
    c.beginPath();
    c.moveTo(x2, y1);
    c.lineTo(x2 + 9, y1 - 5);
    c.lineTo(x2 + 9, y1 + 5);
    c.closePath();
    c.fillStyle = C.top;
    c.fill();
  }

  function draw() {
    const w = scene.width;
    const c = scene.ctx;
    c.clearRect(0, 0, w, scene.height);

    const s = Math.min(1, w / G.W);
    c.save();
    c.translate((w - G.W * s) / 2, (scene.height - G.H * s) / 2);
    c.scale(s, s);

    // 栈的 5 个空位
    for (let i = 0; i < N; i++) {
      const yy = slotTop(i);
      c.setLineDash([5, 4]);
      c.strokeStyle = '#cfd6e0';
      c.lineWidth = 1.2;
      roundRect(c, G.x, yy, G.w, G.h, 8);
      c.stroke();
      c.setLineDash([]);
    }

    // 已压入的元素
    for (let i = 0; i < step; i++) {
      const yy = y[i];
      const isTop = i === step - 1;
      c.fillStyle = isTop ? C.hot : C.cell;
      roundRect(c, G.x, yy, G.w, G.h, 8);
      c.fill();
      c.strokeStyle = isTop ? C.top : C.line;
      c.lineWidth = isTop ? 2.2 : 1.4;
      c.stroke();
      c.fillStyle = C.text;
      c.font = `600 17px ${FONT}`;
      c.textAlign = 'center';
      c.textBaseline = 'middle';
      c.fillText(String(VALS[i]), G.x + G.w / 2, yy + G.h / 2 + 1);
    }

    // 栈底 / 栈顶文字
    c.fillStyle = C.sub;
    c.font = `12px ${FONT}`;
    c.textAlign = 'right';
    c.textBaseline = 'middle';
    c.fillText('栈底', G.x - 14, slotTop(0) + G.h / 2);
    c.fillText('栈顶', G.x - 14, slotTop(N - 1) + G.h / 2);

    if (step === 0) {
      c.fillStyle = C.top;
      c.font = `600 14px ${FONT}`;
      c.textAlign = 'left';
      c.fillText('top = -1（空栈）', G.x + G.w + 22, slotTop(0) + G.h / 2);
    } else {
      const topY = y[step - 1] + G.h / 2;
      arrowLeft(c, G.x + G.w + 62, topY, G.x + G.w + 4);
      c.fillStyle = C.top;
      c.font = `600 14px ${FONT}`;
      c.textAlign = 'left';
      c.fillText('top', G.x + G.w + 70, topY + 1);
      c.fillStyle = C.sub;
      c.font = `12px ${FONT}`;
      c.fillText(`top = ${step - 1}`, G.x + G.w + 70, topY + 22);
    }

    c.restore();
  }

  function frame(dt) {
    const tt = Math.min(1, dt * 8);
    let done = true;
    for (let i = 0; i < VALS.length; i++) {
      y[i] += (ty[i] - y[i]) * tt;
      if (Math.abs(ty[i] - y[i]) > 0.4) done = false;
    }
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
    if (step >= 4) setStep(0);
    stopPlay();
    playing = true;
    playBtn.innerHTML = '&#9208;';
    playBtn.setAttribute('aria-label', '暂停');
    timer = setInterval(function () {
      if (step >= 4) { stopPlay(); return; }
      setStep(step + 1, true);
    }, 1400);
  }

  function setStep(s, auto) {
    if (!auto) stopPlay();
    step = Math.max(0, Math.min(4, s));
    for (let i = 0; i < VALS.length; i++) {
      ty[i] = i < step ? slotTop(i) : slotTop(i) - 70;
    }
    readout.textContent = `${step} / 4`;
    caption.textContent = tips[step];
    prevBtn.style.opacity = step === 0 ? '0.45' : '1';
    nextBtn.style.opacity = step === 4 ? '0.45' : '1';
    if (prism.reducedMotion) {
      for (let i = 0; i < VALS.length; i++) y[i] = ty[i];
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
