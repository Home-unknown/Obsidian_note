链式存储结构的节点中只有一个指示直接后继的指针域，
由此，从某个结点出发只能顺指针向后寻查其他节点。

若要寻查结点的直接前驱、则必须从表头指针出发。

换句话说，
在单链表中，查找直接后继的执行时间为 $O(1)$，而查找直接前驱的执行时间为 $O(n)$。

为克服单链表这种单向性的缺点，可利用双向链表（Double Linked List）。
在双向链表的节点中有两个指针域，一个指向直接后继，另一个指向直接前驱。

```cpp
typedef int ElemType;

typedef struct node
{
	ElemType data;
	
	struct node* prev;
	struct node* next;
}Node;
```

## 1）初始化
```cpp
Node* InitList()
{
	Node* head = (Node*) malloc (sizeof(Node));
	head->data = 0;
	head->next = NULL;
	head->prev = NULL;
	
	return head;
}
```

## 2）头插法
### 动画

```viz
<div class="stage" style="height:300px;background:#fbfbfd;border:1px solid #e3e7ef">
  <canvas id="dh-canvas"></canvas>
  <div style="position:absolute;left:0;right:0;bottom:10px;display:flex;align-items:center;justify-content:center;gap:14px">
    <button id="dh-prev" type="button" aria-label="上一步" style="width:38px;height:38px;border-radius:50%;border:0;background:#b9bec7;color:#fff;font-size:14px;line-height:1;cursor:pointer;padding:0">&#9198;</button>
    <button id="dh-play" type="button" aria-label="播放" style="width:38px;height:38px;border-radius:50%;border:0;background:#b9bec7;color:#fff;font-size:14px;line-height:1;cursor:pointer;padding:0">&#9654;</button>
    <button id="dh-next" type="button" aria-label="下一步" style="width:38px;height:38px;border-radius:50%;border:0;background:#b9bec7;color:#fff;font-size:14px;line-height:1;cursor:pointer;padding:0">&#9197;</button>
    <span id="dh-readout" style="font-size:12px;color:#7a828f;margin-left:4px">0 / 3</span>
  </div>
</div>
<p class="caption" id="dh-caption"></p>
<script>
(() => {
  const FONT = getComputedStyle(document.body).fontFamily || 'sans-serif';
  const C = { line: '#2f3237', text: '#1f2328', sub: '#6b7280', head: '#8fd6f2',
              next: '#f5a623', prev: '#3b82f6' };
  const G = { W: 780, H: 300, boxW: 64, bh: 44, rowY: 150 };

  const tips = [
    '初始：Head(0) ⇄ 10 ⇄ 20。橙色是 next 指针，蓝色是 prev 指针。',
    'new 结点 p，p->data = 99；p->prev = L，p->next = L->next，先让 p 指向头结点和 10。',
    'L->next 不为空，执行 L->next->prev = p：10 的 prev 改指 p。',
    'L->next = p：头结点的 next 指向 p，p 落入链中。最终 Head ⇄ 99 ⇄ 10 ⇄ 20。'
  ];

  const caption = document.getElementById('dh-caption');
  const readout = document.getElementById('dh-readout');
  const prevBtn = document.getElementById('dh-prev');
  const nextBtn = document.getElementById('dh-next');
  const playBtn = document.getElementById('dh-play');
  const scene = prism.canvas('#dh-canvas');

  let step = 0;
  let playing = false, timer = null, loop;
  const pos = { h: [100, 150], n10: [220, 150], n20: [340, 150], p: [160, 60] };
  const target = {};
  Object.keys(pos).forEach(function (id) { target[id] = pos[id].slice(); });

  function layout(s) {
    const m = { h: [100, 150] };
    if (s <= 2) { m.n10 = [220, 150]; m.n20 = [340, 150]; }
    else { m.p = [220, 150]; m.n10 = [340, 150]; m.n20 = [460, 150]; }
    if (s >= 1 && s <= 2) m.p = [160, 60];
    return m;
  }

  function roundRect(c, x, y, w, h, r) {
    c.beginPath();
    c.moveTo(x + r, y);
    c.arcTo(x + w, y, x + w, y + h, r);
    c.arcTo(x + w, y + h, x, y + h, r);
    c.arcTo(x, y + h, x, y, r);
    c.arcTo(x, y, x + w, y, r);
    c.closePath();
  }

  function arrow(c, x1, y1, x2, y2, color) {
    const a = Math.atan2(y2 - y1, x2 - x1);
    c.strokeStyle = color;
    c.lineWidth = 2;
    c.beginPath();
    c.moveTo(x1, y1);
    c.lineTo(x2 - 8 * Math.cos(a), y2 - 8 * Math.sin(a));
    c.stroke();
    c.beginPath();
    c.moveTo(x2, y2);
    c.lineTo(x2 - 9 * Math.cos(a - 0.4), y2 - 9 * Math.sin(a - 0.4));
    c.lineTo(x2 - 9 * Math.cos(a + 0.4), y2 - 9 * Math.sin(a + 0.4));
    c.closePath();
    c.fillStyle = color;
    c.fill();
  }

  function box(c, id, label, head) {
    const q = pos[id];
    c.fillStyle = head ? C.head : '#ffffff';
    roundRect(c, q[0], q[1], G.boxW, G.bh, 9);
    c.fill();
    c.strokeStyle = C.line;
    c.lineWidth = 1.4;
    c.stroke();
    c.fillStyle = C.text;
    c.font = `${head ? '700 13px' : '500 15px'} ${FONT}`;
    c.textAlign = 'center';
    c.textBaseline = 'middle';
    c.fillText(label, q[0] + G.boxW / 2, q[1] + G.bh / 2 + 1);
  }

  function draw() {
    const w = scene.width;
    const c = scene.ctx;
    c.clearRect(0, 0, w, scene.height);

    const s = Math.min(1, w / G.W);
    c.save();
    c.translate((w - G.W * s) / 2, (scene.height - G.H * s) / 2);
    c.scale(s, s);

    const yN = G.rowY + 15, yP = G.rowY + 31;
    function hNext(a, b) { arrow(c, pos[a][0] + G.boxW, yN, pos[b][0], yN, C.next); }
    function hPrev(a, b) { arrow(c, pos[a][0], yP, pos[b][0] + G.boxW, yP, C.prev); }

    if (step >= 1) {
      if (step === 1 || step === 2) {
        // p 悬空：p->prev 指头结点，p->next 指 10
        const p = pos.p;
        arrow(c, p[0] + 24, p[1] + G.bh, pos.h[0] + 50, G.rowY - 3, C.prev);
        arrow(c, p[0] + 40, p[1] + G.bh, pos.n10[0] + 14, G.rowY - 3, C.next);
        if (step >= 2) {
          arrow(c, pos.n10[0] + 50, G.rowY - 3, p[0] + 40, p[1] + G.bh, C.prev);
        }
      } else {
        hNext('h', 'p'); hPrev('p', 'h');
        hNext('p', 'n10'); hPrev('n10', 'p');
      }
    }

    if (step <= 2) {
      hNext('h', 'n10');
      if (step <= 1) hPrev('n10', 'h');
      hNext('n10', 'n20');
      hPrev('n20', 'n10');
    } else {
      hNext('n10', 'n20');
      hPrev('n20', 'n10');
    }

    box(c, 'h', 'Head', true);
    box(c, 'n10', '10');
    box(c, 'n20', '20');
    if (step >= 1) {
      box(c, 'p', '99');
      c.fillStyle = C.sub;
      c.font = `600 12px ${FONT}`;
      c.textAlign = 'center';
      c.fillText('p', pos.p[0] + G.boxW / 2, pos.p[1] - 10);
    }

    c.restore();
  }

  function frame(dt) {
    const tt = Math.min(1, dt * 9);
    let done = true;
    Object.keys(target).forEach(function (id) {
      pos[id][0] += (target[id][0] - pos[id][0]) * tt;
      pos[id][1] += (target[id][1] - pos[id][1]) * tt;
      if (Math.abs(target[id][0] - pos[id][0]) > 0.4 || Math.abs(target[id][1] - pos[id][1]) > 0.4) done = false;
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
    if (step >= 3) setStep(0);
    stopPlay();
    playing = true;
    playBtn.innerHTML = '&#9208;';
    playBtn.setAttribute('aria-label', '暂停');
    timer = setInterval(function () {
      if (step >= 3) { stopPlay(); return; }
      setStep(step + 1, true);
    }, 1600);
  }

  function setStep(s, auto) {
    if (!auto) stopPlay();
    step = Math.max(0, Math.min(3, s));
    const m = layout(step);
    Object.keys(m).forEach(function (id) { target[id] = m[id]; });
    readout.textContent = `${step} / 3`;
    caption.textContent = tips[step];
    prevBtn.style.opacity = step === 0 ? '0.45' : '1';
    nextBtn.style.opacity = step === 3 ? '0.45' : '1';
    if (prism.reducedMotion) {
      Object.keys(m).forEach(function (id) { pos[id] = m[id].slice(); });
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

### 代码
```cpp
int InsertHead(Node* L, ElemType e)
{
	Node* p = (Node*) malloc (sizeof(Node));
	p->data = e;
	p->prev = L;
	p->next = L->next;
	
	if(L->next != NULL)
		L->next->prev = p;
	
	L->next = p;
	
	return 1;
}
```

## 3）尾插法
```cpp
//获取尾节点
Node* GetTail(Node* L)
{
	Node* p = L;
	
	while(p->next != NULL)
		p = p->next;
	
	return p;
}

Node* InsertTail(Node* tail, ElemType e)
{
	Node* p = (Node*) malloc (sizeof(Node));
	p->data = e;
	p->prev = tail;
	tail->next = p;
	p->next = NULL;
	
	retrun p;
}
```

## 4）在指定的位置插入
```cpp
int InsertNode(Node* L, int pos, ElemType e)
{
	//找到插入节点的前驱节点
	Node* p = L;
	int i = 0;
	while(i < pos-1)
	{
		P = P->next;
		i++;
		
		if(p = NULL) 
			return 0;	
	}
		
	//插入
	Node* q = (Node*) malloc (sizeof(Node));
	q->data = e;
	q->prev = p;
	q->next = p->next;
	p->next->prev = q;
	p->next = q;
	
	return 1;
}
```

## 5）删除节点
```cpp
int DeleteNode(Node* L, int pos, ElemType e)
{
	//找到插入节点的前驱节点
	Node* p = L;
	int i = 0;
	while(i < pos-1)
	{
		P = P->next;
		i++;
		if(p = NULL) 
			return 0;	
	}
	
	//位置合理
	if(p->next == NULL)
	{
		printf("要删除的位置错误\n");
		return 0;
	}
	
	//插入
	Node* q = p->next;
	p->next = q->next;
	q->next->prev = p;
	free(q);
	
	return 1;
}
```