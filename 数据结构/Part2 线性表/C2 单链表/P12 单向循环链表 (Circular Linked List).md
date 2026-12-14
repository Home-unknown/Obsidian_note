循环链表是另一种形式的链式存储结构。
其特点是：表中最后一个节点的指针域指向头节点，整个链表形成一个环。

- 当链表遍历时，判别当前指针 p 是否指向表尾终点的终止条件不同。
	- 在单链表中，判别条件为 `p != NULL` 或  `p->next != NULL`
	- 在循环单链表中，判别条件为 `p != L` 或  `p->next != L`

![[单向循环链表.png]]

## 判断链表是否有环
![[循环链表.png]]
### 动画

```viz
<div class="stage" style="height:340px;background:#fbfbfd;border:1px solid #e3e7ef">
  <canvas id="cy-canvas"></canvas>
  <div style="position:absolute;left:0;right:0;bottom:10px;display:flex;align-items:center;justify-content:center;gap:14px">
    <button id="cy-prev" type="button" aria-label="上一步" style="width:38px;height:38px;border-radius:50%;border:0;background:#b9bec7;color:#fff;font-size:14px;line-height:1;cursor:pointer;padding:0">&#9198;</button>
    <button id="cy-play" type="button" aria-label="播放" style="width:38px;height:38px;border-radius:50%;border:0;background:#b9bec7;color:#fff;font-size:14px;line-height:1;cursor:pointer;padding:0">&#9654;</button>
    <button id="cy-next" type="button" aria-label="下一步" style="width:38px;height:38px;border-radius:50%;border:0;background:#b9bec7;color:#fff;font-size:14px;line-height:1;cursor:pointer;padding:0">&#9197;</button>
    <span id="cy-readout" style="font-size:12px;color:#7a828f;margin-left:4px">0 / 6</span>
  </div>
</div>
<p class="caption" id="cy-caption"></p>
<script>
(() => {
  const FONT = getComputedStyle(document.body).fontFamily || 'sans-serif';
  const C = { line: '#2f3237', text: '#1f2328', sub: '#6b7280', head: '#8fd6f2',
              arrow: '#f5a623', fast: '#e5484d', slow: '#3b82f6', hit: '#22a06b' };
  const P = {
    h: [30, 140], n1: [110, 140], n2: [190, 140], n3: [270, 140],
    n4: [410, 60], n5: [490, 60], n6: [590, 140],
    n7: [490, 200], n8: [410, 200]
  };
  const E = [['h','n1'],['n1','n2'],['n2','n3'],['n3','n4'],['n4','n5'],['n5','n6'],
             ['n6','n7'],['n7','n8'],['n8','n3']];
  const L = { h: 'Head', n1: '1', n2: '2', n3: '3', n4: '4', n5: '5', n6: '6', n7: '7', n8: '8' };
  const STEPS = [['h','h'],['n2','n1'],['n4','n2'],['n6','n3'],['n8','n4'],['n3','n5'],['n6','n6']];
  const tips = [
    '初始：fast = slow = head。链表 1 → 2 → 3 后进入环 3 → 4 → 5 → 6 → 7 → 8 → 3。',
    'fast 走两步到 2，slow 走一步到 1。',
    'fast 到 4，slow 到 2。',
    'fast 到 6，slow 到 3（slow 进入环的入口）。',
    'fast 到 8，slow 到 4。',
    'fast 到 3，slow 到 5。',
    'fast 到 6，slow 也到 6：fast == slow，说明链表有环，相遇点是 6。'
  ];

  const caption = document.getElementById('cy-caption');
  const readout = document.getElementById('cy-readout');
  const prevBtn = document.getElementById('cy-prev');
  const nextBtn = document.getElementById('cy-next');
  const playBtn = document.getElementById('cy-play');
  const scene = prism.canvas('#cy-canvas');

  let step = 0;
  let playing = false, timer = null;

  function roundRect(c, x, y, w, h, r) {
    c.beginPath();
    c.moveTo(x + r, y);
    c.arcTo(x + w, y, x + w, y + h, r);
    c.arcTo(x + w, y + h, x, y + h, r);
    c.arcTo(x, y + h, x, y, r);
    c.arcTo(x, y, x + w, y, r);
    c.closePath();
  }

  function arrow(c, x1, y1, x2, y2) {
    const a = Math.atan2(y2 - y1, x2 - x1);
    c.strokeStyle = C.arrow;
    c.lineWidth = 2;
    c.beginPath();
    c.moveTo(x1, y1);
    c.lineTo(x2 - 9 * Math.cos(a), y2 - 9 * Math.sin(a));
    c.stroke();
    c.beginPath();
    c.moveTo(x2, y2);
    c.lineTo(x2 - 10 * Math.cos(a - 0.4), y2 - 10 * Math.sin(a - 0.4));
    c.lineTo(x2 - 10 * Math.cos(a + 0.4), y2 - 10 * Math.sin(a + 0.4));
    c.closePath();
    c.fillStyle = C.arrow;
    c.fill();
  }

  function edgePoint(a, b) {
    const dx = b[0] - a[0], dy = b[1] - a[1];
    const d = Math.hypot(dx, dy) || 1;
    const x1 = a[0] + 32 + (dx / d) * 30;
    const y1 = a[1] + 20 + (dy / d) * 16;
    const x2 = b[0] + 32 - (dx / d) * 34;
    const y2 = b[1] + 20 - (dy / d) * 22;
    return [x1, y1, x2, y2];
  }

  function tag(c, id, label, color, above, hit) {
    const p = P[id];
    const x = p[0] + 32;
    const textY = above ? p[1] - 46 : p[1] + 62;
    const ly1 = above ? p[1] - 38 : p[1] + 54;
    const ly2 = above ? p[1] - 20 : p[1] + 46;
    const tipY = above ? p[1] - 4 : p[1] + 42;
    const baseY = above ? p[1] - 12 : p[1] + 50;
    c.fillStyle = color;
    c.font = `600 12px ${FONT}`;
    c.textAlign = 'center';
    c.textBaseline = 'alphabetic';
    c.fillText(label, x, textY);
    c.strokeStyle = color;
    c.lineWidth = 1.4;
    c.beginPath();
    c.moveTo(x, ly1);
    c.lineTo(x, ly2);
    c.stroke();
    c.beginPath();
    c.moveTo(x, tipY);
    c.lineTo(x - 4, baseY);
    c.lineTo(x + 4, baseY);
    c.closePath();
    c.fillStyle = color;
    c.fill();
  }

  function draw() {
    const w = scene.width;
    const c = scene.ctx;
    c.clearRect(0, 0, w, scene.height);

    const s = Math.min(1, w / 780);
    c.save();
    c.translate((w - 780 * s) / 2, (340 - 340 * s) / 2);
    c.scale(s, s);

    E.forEach(function (e) {
      const q = edgePoint(P[e[0]], P[e[1]]);
      arrow(c, q[0], q[1], q[2], q[3]);
    });

    Object.keys(P).forEach(function (id) {
      const q = P[id];
      c.fillStyle = id === 'h' ? C.head : '#ffffff';
      roundRect(c, q[0], q[1], 64, 40, 9);
      c.fill();
      c.strokeStyle = C.line;
      c.lineWidth = 1.4;
      c.stroke();
      c.fillStyle = C.text;
      c.font = `${id === 'h' ? '700 13px' : '500 14px'} ${FONT}`;
      c.textAlign = 'center';
      c.textBaseline = 'middle';
      c.fillText(L[id], q[0] + 32, q[1] + 21);
    });

    const st = STEPS[step];
    const meet = st[0] === st[1];
    if (meet) {
      const q = P[st[0]];
      c.strokeStyle = C.hit;
      c.lineWidth = 3;
      roundRect(c, q[0] - 4, q[1] - 4, 72, 48, 11);
      c.stroke();
    }

    tag(c, st[0], 'Fast', C.fast, true, meet);
    tag(c, st[1], 'Slow', C.slow, false, meet);

    c.restore();
  }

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
    }, 1400);
  }

  function setStep(s, auto) {
    if (!auto) stopPlay();
    step = Math.max(0, Math.min(6, s));
    readout.textContent = `${step} / 6`;
    caption.textContent = tips[step];
    prevBtn.style.opacity = step === 0 ? '0.45' : '1';
    nextBtn.style.opacity = step === 6 ? '0.45' : '1';
    draw();
  }

  prevBtn.addEventListener('click', function () { setStep(step - 1); });
  nextBtn.addEventListener('click', function () { setStep(step + 1); });
  playBtn.addEventListener('click', function () { if (playing) stopPlay(); else startPlay(); });

  setStep(0);
})();
</script>
```

### 代码
```cpp
int IsCycle(Node* head)
{
	Node* fast = head;
	Node* slow = head;
	
	while(fast != NULL && fast->next != NULL)
	{
		fast  = fast->next->next;
		slow = slow->next;
		
		if(fast == slow) return 1;
	}
	
	return 0;
}
```

## 判断环的入口在哪
相遇后，把 fast 重新指向头节点，slow 留在相遇点，然后两个指针每次各走一步，相遇处就是环的入口

### 动画

```viz
<div class="stage" style="height:340px;background:#fbfbfd;border:1px solid #e3e7ef">
  <canvas id="en-canvas"></canvas>
  <div style="position:absolute;left:0;right:0;bottom:10px;display:flex;align-items:center;justify-content:center;gap:14px">
    <button id="en-prev" type="button" aria-label="上一步" style="width:38px;height:38px;border-radius:50%;border:0;background:#b9bec7;color:#fff;font-size:14px;line-height:1;cursor:pointer;padding:0">&#9198;</button>
    <button id="en-play" type="button" aria-label="播放" style="width:38px;height:38px;border-radius:50%;border:0;background:#b9bec7;color:#fff;font-size:14px;line-height:1;cursor:pointer;padding:0">&#9654;</button>
    <button id="en-next" type="button" aria-label="下一步" style="width:38px;height:38px;border-radius:50%;border:0;background:#b9bec7;color:#fff;font-size:14px;line-height:1;cursor:pointer;padding:0">&#9197;</button>
    <span id="en-readout" style="font-size:12px;color:#7a828f;margin-left:4px">0 / 3</span>
  </div>
</div>
<p class="caption" id="en-caption"></p>
<script>
(() => {
  const FONT = getComputedStyle(document.body).fontFamily || 'sans-serif';
  const C = { line: '#2f3237', text: '#1f2328', sub: '#6b7280', head: '#8fd6f2',
              arrow: '#f5a623', fast: '#e5484d', slow: '#3b82f6', hit: '#22a06b' };
  const P = {
    h: [30, 140], n1: [110, 140], n2: [190, 140], n3: [270, 140],
    n4: [410, 60], n5: [490, 60], n6: [590, 140],
    n7: [490, 200], n8: [410, 200]
  };
  const E = [['h','n1'],['n1','n2'],['n2','n3'],['n3','n4'],['n4','n5'],['n5','n6'],
             ['n6','n7'],['n7','n8'],['n8','n3']];
  const L = { h: 'Head', n1: '1', n2: '2', n3: '3', n4: '4', n5: '5', n6: '6', n7: '7', n8: '8' };
  const STEPS = [['h','n6'],['n1','n7'],['n2','n8'],['n3','n3']];
  const tips = [
    '已经找到相遇点 6。把 fast 重新指向头节点，slow 留在相遇点 6。',
    'fast 走到 1，slow 走到 7。',
    'fast 走到 2，slow 走到 8。',
    'fast 走到 3，slow 也走到 3：两者在环的入口相遇，入口就是 3。'
  ];

  const caption = document.getElementById('en-caption');
  const readout = document.getElementById('en-readout');
  const prevBtn = document.getElementById('en-prev');
  const nextBtn = document.getElementById('en-next');
  const playBtn = document.getElementById('en-play');
  const scene = prism.canvas('#en-canvas');

  let step = 0;
  let playing = false, timer = null;

  function roundRect(c, x, y, w, h, r) {
    c.beginPath();
    c.moveTo(x + r, y);
    c.arcTo(x + w, y, x + w, y + h, r);
    c.arcTo(x + w, y + h, x, y + h, r);
    c.arcTo(x, y + h, x, y, r);
    c.arcTo(x, y, x + w, y, r);
    c.closePath();
  }

  function arrow(c, x1, y1, x2, y2) {
    const a = Math.atan2(y2 - y1, x2 - x1);
    c.strokeStyle = C.arrow;
    c.lineWidth = 2;
    c.beginPath();
    c.moveTo(x1, y1);
    c.lineTo(x2 - 9 * Math.cos(a), y2 - 9 * Math.sin(a));
    c.stroke();
    c.beginPath();
    c.moveTo(x2, y2);
    c.lineTo(x2 - 10 * Math.cos(a - 0.4), y2 - 10 * Math.sin(a - 0.4));
    c.lineTo(x2 - 10 * Math.cos(a + 0.4), y2 - 10 * Math.sin(a + 0.4));
    c.closePath();
    c.fillStyle = C.arrow;
    c.fill();
  }

  function edgePoint(a, b) {
    const dx = b[0] - a[0], dy = b[1] - a[1];
    const d = Math.hypot(dx, dy) || 1;
    const x1 = a[0] + 32 + (dx / d) * 30;
    const y1 = a[1] + 20 + (dy / d) * 16;
    const x2 = b[0] + 32 - (dx / d) * 34;
    const y2 = b[1] + 20 - (dy / d) * 22;
    return [x1, y1, x2, y2];
  }

  function tag(c, id, label, color, above, hit) {
    const p = P[id];
    const x = p[0] + 32;
    const textY = above ? p[1] - 46 : p[1] + 62;
    const ly1 = above ? p[1] - 38 : p[1] + 54;
    const ly2 = above ? p[1] - 20 : p[1] + 46;
    const tipY = above ? p[1] - 4 : p[1] + 42;
    const baseY = above ? p[1] - 12 : p[1] + 50;
    c.fillStyle = color;
    c.font = `600 12px ${FONT}`;
    c.textAlign = 'center';
    c.textBaseline = 'alphabetic';
    c.fillText(label, x, textY);
    c.strokeStyle = color;
    c.lineWidth = 1.4;
    c.beginPath();
    c.moveTo(x, ly1);
    c.lineTo(x, ly2);
    c.stroke();
    c.beginPath();
    c.moveTo(x, tipY);
    c.lineTo(x - 4, baseY);
    c.lineTo(x + 4, baseY);
    c.closePath();
    c.fillStyle = color;
    c.fill();
  }

  function draw() {
    const w = scene.width;
    const c = scene.ctx;
    c.clearRect(0, 0, w, scene.height);

    const s = Math.min(1, w / 780);
    c.save();
    c.translate((w - 780 * s) / 2, (340 - 340 * s) / 2);
    c.scale(s, s);

    E.forEach(function (e) {
      const q = edgePoint(P[e[0]], P[e[1]]);
      arrow(c, q[0], q[1], q[2], q[3]);
    });

    Object.keys(P).forEach(function (id) {
      const q = P[id];
      c.fillStyle = id === 'h' ? C.head : '#ffffff';
      roundRect(c, q[0], q[1], 64, 40, 9);
      c.fill();
      c.strokeStyle = C.line;
      c.lineWidth = 1.4;
      c.stroke();
      c.fillStyle = C.text;
      c.font = `${id === 'h' ? '700 13px' : '500 14px'} ${FONT}`;
      c.textAlign = 'center';
      c.textBaseline = 'middle';
      c.fillText(L[id], q[0] + 32, q[1] + 21);
    });

    const st = STEPS[step];
    const meet = st[0] === st[1];
    if (meet) {
      const q = P[st[0]];
      c.strokeStyle = C.hit;
      c.lineWidth = 3;
      roundRect(c, q[0] - 4, q[1] - 4, 72, 48, 11);
      c.stroke();
    }

    tag(c, st[0], 'Fast', C.fast, true, meet);
    tag(c, st[1], 'Slow', C.slow, false, meet);

    c.restore();
  }

  scene.onResize(function () { draw(); });

  function stopPlay() {
    if (timer) { clearInterval(timer); timer = null; }
    playing = false;
    playBtn.innerHTML = '&#9654;';
    playBtn.setAttribute('aria-label', '播放');
  }

  function startPlay() {
    if (step >= 3) setStep(0);
    stopPlay();
    playing = true;
    playBtn.innerHTML = '&#9208;';
    playBtn.setAttribute('aria-label', '暂停');
    timer = setInterval(function () {
      if (step >= 3) { stopPlay(); return; }
      setStep(step + 1, true);
    }, 1400);
  }

  function setStep(s, auto) {
    if (!auto) stopPlay();
    step = Math.max(0, Math.min(3, s));
    readout.textContent = `${step} / 3`;
    caption.textContent = tips[step];
    prevBtn.style.opacity = step === 0 ? '0.45' : '1';
    nextBtn.style.opacity = step === 3 ? '0.45' : '1';
    draw();
  }

  prevBtn.addEventListener('click', function () { setStep(step - 1); });
  nextBtn.addEventListener('click', function () { setStep(step + 1); });
  playBtn.addEventListener('click', function () { if (playing) stopPlay(); else startPlay(); });

  setStep(0);
})();
</script>
```

### 代码
```cpp
Node* FindCycleEntry(Node* head)
{
	Node* fast = head;
	Node* slow = head;

	// 1. 先判断有没有环，并让 fast、slow 在环内相遇
	while(fast != NULL && fast->next != NULL)
	{
		fast = fast->next->next;
		slow = slow->next;
		if(fast == slow) break;
	}

	if(fast == NULL || fast->next == NULL) return NULL;  // 无环

	// 2. fast 回到头节点，slow 留在相遇点，同步走
	fast = head;
	while(fast != slow)
	{
		fast = fast->next;
		slow = slow->next;
	}

	return fast;   // 相遇点就是环的入口
}
```