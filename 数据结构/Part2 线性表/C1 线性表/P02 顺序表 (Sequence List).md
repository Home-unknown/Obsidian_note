用一组连续的内存单元一次存储线性表的各个元素，也就是说，
逻辑上相邻的元素，实际的物理存储空间也是连续的。

> e.g. 数组


==高内聚，低耦合==
耦合：“牵一发而动全身”，改了一个地方之后，程序其他地方也要进行大量修改，相反则为“解耦合”。

## 0）ADT
```cpp
#define MAXSIZE 100
typedef int ElemType;

typedef struct
{
	ElemType data[MAXSIZE];
	int length;          // 当前元素个数
}SeqList;
```

## 1）初始化
```cpp
void initList(SeqList& L)
{
	L.length = 0;
}
```

## 2）尾加法
```cpp
//将 元素e 添加到 列表L 的末尾，然后长度 length 自增
bool TailAppendElem(SeqList& L, ElemType e)
{
	if (L.length >= MAXSIZE) { cout << "顺序表已满" << endl; return false; }
	
	L.data[L.length] = e;
	L.length++;
	
	return true;
}
```

## 3）遍历
```cpp
void PrintList(SeqList& L)
{
	for(int i = 0; i < L.length; i++)
		cout << L.data[i] << endl;
}
```

## 4）插入元素
先要判断数组是否越界，插入的位置是否合理

顺序表插入 **最好时间复杂度**：$O(1)$ --- 最后一个位置
顺序表插入 **最好时间复杂度**：$O(n)$ --- 第一个位置

```cpp
bool InsertList(SeqList &L, int pos, int e) // 在 pos 下标插入 e，pos ∈ [0, length]
{
	// pos == length 表示插在表尾（追加）
    if (pos < 0 || pos > L.length)   
        return false;
    // 表满，不能再插入
    if (L.length >= MAXSIZE)        
        return false;
      
    // 元素后移：必须从表尾开始，否则前面的值会被覆盖
    for(int i = L.length; i > pos; i--){
        L.data[i] = L.data[i-1];
    }
    L.data[pos] = e;
    L.length ++;
    return true;
}
```

##### 动画
```viz
<div class="toolbar">
  <button class="chip" id="il-prev" type="button">上一步</button>
  <input id="il-step" type="range" min="0" max="2" step="1" value="0" aria-label="动画步骤">
  <button class="chip" id="il-next" type="button">下一步</button>
  <span class="label" id="il-readout">步骤 0 / 2</span>
</div>
<div class="stage" style="height:200px">
  <canvas id="il-canvas"></canvas>
</div>
<p class="caption" id="il-caption"></p>
<script>
(() => {
  const A = [11, 22, 33, 44, 55];
  const POS = 2, VAL = 99, MAXLEN = 8;
  const FONT = getComputedStyle(document.body).fontFamily || 'sans-serif';
  // .stage 是深色场景，固定用浅色绘制（两种主题下都一致）
  const C = {
    text: '#e8ecf5', dim: '#8b93a7', line: '#39415a',
    slot: '#161b28', cell: '#222a3d',
    accent: '#7aa2ff', accentSoft: 'rgba(122,162,255,.18)',
    accentFill: 'rgba(122,162,255,.45)'
  };

  const slider = document.getElementById('il-step');
  const readout = document.getElementById('il-readout');
  const caption = document.getElementById('il-caption');
  const prev = document.getElementById('il-prev');
  const next = document.getElementById('il-next');
  const scene = prism.canvas('#il-canvas');

  let step = 0;
  let appear = 0;                    // 新元素 99 的淡入进度 0→1
  const x = A.map((_, i) => i);      // 每个元素当前所在的浮点下标
  let loop;

  const tips = [
    '初始状态：length = 5。要在下标 2 插入 99，先给新元素腾出位置。',
    '第 1 步（后移）：i 从 length = 5 递减到 pos + 1 = 3，执行 data[i] = data[i-1]，33 / 44 / 55 各后移一格，下标 2 空出。',
    '第 2 步（写入）：data[2] = 99，length++ 后等于 6，插入完成。注意必须从表尾开始后移，否则元素会被覆盖。'
  ];

  function rr(c, x0, y0, w, h, r) {
    c.beginPath();
    c.moveTo(x0 + r, y0);
    c.arcTo(x0 + w, y0, x0 + w, y0 + h, r);
    c.arcTo(x0 + w, y0 + h, x0, y0 + h, r);
    c.arcTo(x0, y0 + h, x0, y0, r);
    c.arcTo(x0, y0, x0 + w, y0, r);
    c.closePath();
  }

  function draw() {
    const w = scene.width;
    const c = scene.ctx;
    c.clearRect(0, 0, w, scene.height);

    const gap = 8, bh = 52;
    const bw = Math.max(26, Math.min(54, (w - 56 - gap * 7) / 8));
    const totalW = bw * 8 + gap * 7;
    const x0 = (w - totalW) / 2;
    const y0 = 80;
    const left = i => x0 + i * (bw + gap);

    // 标题行：窄容器时把 length 信息换到第二行，避免和标题重叠
    const title = '顺序表插入：在下标 2 插入 99';
    const info = `length = ${step >= 2 ? 6 : 5}    MAXSIZE = 8`;
    c.textAlign = 'left';
    c.fillStyle = C.text;
    c.font = `600 ${w < 520 ? 14 : 15}px ${FONT}`;
    c.fillText(title, 20, 30);
    const titleW = c.measureText(title).width;
    c.font = `13px ${FONT}`;
    const infoW = c.measureText(info).width;
    const sameLine = 20 + titleW + 24 + infoW + 20 <= w;
    c.textAlign = 'right';
    c.fillStyle = C.dim;
    c.fillText(info, w - 20, sameLine ? 30 : 52);
    if (sameLine) {
      c.textAlign = 'left';
      c.font = `12px ${FONT}`;
      c.fillText('逻辑相邻 → 物理相邻，插入要把 pos 之后的元素整体后移', 20, 52);
    }

    // 8 个槽位
    for (let i = 0; i < MAXLEN; i++) {
      rr(c, left(i), y0, bw, bh, 8);
      c.fillStyle = C.slot;
      c.fill();
      c.strokeStyle = C.line;
      c.lineWidth = 1;
      c.stroke();

      c.textAlign = 'center';
      c.fillStyle = C.dim;
      c.font = `11px ${FONT}`;
      c.fillText(`[${i}]`, left(i) + bw / 2, y0 - 10);
    }

    // 空出来的插入位置
    if (step >= 1) {
      rr(c, left(POS), y0, bw, bh, 8);
      c.strokeStyle = C.accent;
      c.setLineDash([5, 4]);
      c.lineWidth = 1.5;
      c.stroke();
      c.setLineDash([]);
      if (appear < 0.05) {
        c.fillStyle = C.dim;
        c.font = `11px ${FONT}`;
        c.textAlign = 'center';
        c.fillText('空位', left(POS) + bw / 2, y0 + bh / 2 + 4);
      }
    }

    // 原数组元素（下标变化时平滑移动）
    c.textBaseline = 'middle';
    for (let i = 0; i < A.length; i++) {
      const ex = left(x[i]);
      const moved = step === 1 && i >= POS;
      rr(c, ex, y0, bw, bh, 8);
      c.fillStyle = moved ? C.accentSoft : C.cell;
      c.fill();
      c.strokeStyle = moved ? C.accent : C.line;
      c.lineWidth = moved ? 1.5 : 1;
      c.stroke();
      c.fillStyle = C.text;
      c.font = `600 18px ${FONT}`;
      c.textAlign = 'center';
      c.fillText(String(A[i]), ex + bw / 2, y0 + bh / 2 + 1);
    }

    // 步骤 0：标出将要插入的位置
    if (step === 0) {
      rr(c, left(POS) - 2, y0 - 2, bw + 4, bh + 4, 10);
      c.strokeStyle = C.accent;
      c.lineWidth = 2;
      c.stroke();
    }

    // 新元素 99 淡入
    if (appear > 0.01) {
      c.save();
      c.globalAlpha = appear;
      rr(c, left(POS), y0, bw, bh, 8);
      c.fillStyle = C.accentFill;
      c.fill();
      c.strokeStyle = C.accent;
      c.lineWidth = 2;
      c.stroke();
      c.fillStyle = C.text;
      c.font = `700 18px ${FONT}`;
      c.textAlign = 'center';
      c.textBaseline = 'middle';
      c.fillText(String(VAL), left(POS) + bw / 2, y0 + bh / 2 + 1);
      c.restore();
    }

    c.textBaseline = 'alphabetic';
    c.textAlign = 'center';
    c.fillStyle = C.dim;
    c.font = `12px ${FONT}`;
    c.fillText('← 后移方向：从表尾开始，i 递减到 pos + 1', w / 2, y0 + bh + 28);
  }

  function frame(dt) {
    let moving = false;
    const k = Math.min(1, dt * 10) || 0.35;
    for (let i = 0; i < A.length; i++) {
      const target = (step >= 1 && i >= POS) ? i + 1 : i;
      const d = target - x[i];
      if (Math.abs(d) > 0.005) { x[i] += d * k; moving = true; }
      else x[i] = target;
    }
    const ta = step >= 2 ? 1 : 0;
    if (Math.abs(ta - appear) > 0.01) { appear += (ta - appear) * k; moving = true; }
    else appear = ta;
    draw();
    if (!moving) loop.pause();
  }

  loop = prism.animate(frame, { autoplay: false });
  scene.onResize(draw);

  function setStep(s) {
    step = Math.max(0, Math.min(2, s));
    slider.value = String(step);
    readout.textContent = `步骤 ${step} / 2`;
    caption.textContent = tips[step];
    prev.disabled = step === 0;
    next.disabled = step === 2;
    if (prism.reducedMotion) {
      for (let i = 0; i < A.length; i++) x[i] = (step >= 1 && i >= POS) ? i + 1 : i;
      appear = step >= 2 ? 1 : 0;
      draw();
    } else {
      loop.play();
      loop.redraw();
    }
    prism.resize();
  }

  slider.addEventListener('input', () => setStep(Number(slider.value)));
  prev.addEventListener('click', () => setStep(step - 1));
  next.addEventListener('click', () => setStep(step + 1));

  setStep(0);
})();
</script>
```

## 5）删除元素

```cpp
// 删除下标 pos 的元素，被删除的值通过 e 返回；pos ∈ [0, length-1]
bool DeleteList(SeqList &L, int pos, ElemType &e)
{
    if (pos < 0 || pos >= L.length)   // 注意：length 处没有元素，不能取等号
        return false;
    e = L.data[pos];                  // 先保存被删元素，后面会被覆盖
    // 元素前移：从 pos+1 开始依次左移，把后面的元素盖到前面
    for (int i = pos + 1; i < L.length; i++) {
        L.data[i - 1] = L.data[i];
    }
    L.length--;                       // 长度减一，最后一个位置作废
    return true;
}
```

> 动画为了看清过程，把删除拆成「空出下标 2」「前移补位」两步，最后再执行 `length--`；
> 代码里 `e = L.data[pos]` 保存完被删值后，紧接着就进入前移循环，中间并没有真正的空位。

##### 动画
```viz
<div class="toolbar">
  <button class="chip" id="dl-prev" type="button">上一步</button>
  <input id="dl-step" type="range" min="0" max="3" step="1" value="0" aria-label="删除动画步骤">
  <button class="chip" id="dl-next" type="button">下一步</button>
  <span class="label" id="dl-readout">步骤 0 / 3</span>
</div>
<div class="stage" style="height:200px">
  <canvas id="dl-canvas"></canvas>
</div>
<p class="caption" id="dl-caption"></p>
<script>
(() => {
  const A = [11, 22, 33, 44, 55];
  const POS = 2, MAXLEN = 8;
  const FONT = getComputedStyle(document.body).fontFamily || 'sans-serif';
  // .stage 是深色场景，固定用浅色绘制，两种主题下一致
  const C = {
    text: '#e8ecf5', dim: '#8b93a7', line: '#39415a',
    slot: '#161b28', cell: '#222a3d',
    accent: '#7aa2ff', accentSoft: 'rgba(122,162,255,.18)',
    danger: '#ff7a90', dangerSoft: 'rgba(255,122,144,.16)'
  };

  const slider = document.getElementById('dl-step');
  const readout = document.getElementById('dl-readout');
  const caption = document.getElementById('dl-caption');
  const prev = document.getElementById('dl-prev');
  const next = document.getElementById('dl-next');
  const scene = prism.canvas('#dl-canvas');

  let step = 0;
  let gone = 0;                      // 33 被移除的进度 0→1
  const x = A.map((_, i) => i);      // 每个元素当前所在的浮点下标
  let loop;

  const tips = [
    '初始状态：length = 5。要删除下标 2 的元素 33，先用 e 把它保存下来。',
    '第 1 步（删除）：e = data[2] = 33，33 被移出，下标 2 空出（此时 length 仍是 5）。',
    '第 2 步（前移）：i 从 pos + 1 = 3 递增到 length - 1 = 4，执行 data[i-1] = data[i]，44、55 依次左移补上空位。',
    '第 3 步（收尾）：length-- 后等于 4。删除只需返回被删值 e，不用释放空间。'
  ];

  function rr(c, x0, y0, w, h, r) {
    c.beginPath();
    c.moveTo(x0 + r, y0);
    c.arcTo(x0 + w, y0, x0 + w, y0 + h, r);
    c.arcTo(x0 + w, y0 + h, x0, y0 + h, r);
    c.arcTo(x0, y0 + h, x0, y0, r);
    c.arcTo(x0, y0, x0 + w, y0, r);
    c.closePath();
  }

  function draw() {
    const w = scene.width;
    const c = scene.ctx;
    c.clearRect(0, 0, w, scene.height);

    const len = step >= 3 ? 4 : 5;
    const title = '顺序表删除：删除下标 2 的元素';
    const info = `length = ${len}    MAXSIZE = 8`;
    c.textAlign = 'left';
    c.fillStyle = C.text;
    c.font = `600 ${w < 520 ? 14 : 15}px ${FONT}`;
    c.fillText(title, 20, 30);
    const titleW = c.measureText(title).width;
    c.font = `13px ${FONT}`;
    const infoW = c.measureText(info).width;
    const sameLine = 20 + titleW + 24 + infoW + 20 <= w;
    c.textAlign = 'right';
    c.fillStyle = C.dim;
    c.fillText(info, w - 20, sameLine ? 30 : 52);
    if (sameLine) {
      c.textAlign = 'left';
      c.font = `12px ${FONT}`;
      c.fillText('删除是插入的逆操作：把 pos 之后的元素整体前移', 20, 52);
    }

    const gap = 8, bh = 52;
    const bw = Math.max(26, Math.min(54, (w - 56 - gap * 7) / 8));
    const totalW = bw * 8 + gap * 7;
    const x0 = (w - totalW) / 2;
    const y0 = 80;
    const left = i => x0 + i * (bw + gap);

    // 8 个槽位
    for (let i = 0; i < MAXLEN; i++) {
      rr(c, left(i), y0, bw, bh, 8);
      c.fillStyle = C.slot;
      c.fill();
      c.strokeStyle = C.line;
      c.lineWidth = 1;
      c.stroke();

      c.textAlign = 'center';
      c.fillStyle = C.dim;
      c.font = `11px ${FONT}`;
      c.fillText(`[${i}]`, left(i) + bw / 2, y0 - 10);
    }

    // 步骤 0：标出待删除的位置
    if (step === 0) {
      rr(c, left(POS) - 2, y0 - 2, bw + 4, bh + 4, 10);
      c.strokeStyle = C.danger;
      c.lineWidth = 2;
      c.stroke();
    }

    // 步骤 1：33 已删除，下标 2 暂时留空，等待后面的元素前移
    if (step === 1) {
      rr(c, left(POS), y0, bw, bh, 8);
      c.fillStyle = 'rgba(255,255,255,.03)';
      c.fill();
      c.strokeStyle = C.dim;
      c.setLineDash([5, 4]);
      c.lineWidth = 1.5;
      c.stroke();
      c.setLineDash([]);
      c.fillStyle = C.dim;
      c.font = `11px ${FONT}`;
      c.textAlign = 'center';
      c.textBaseline = 'middle';
      c.fillText('空位', left(POS) + bw / 2, y0 + bh / 2 + 1);
    }

    // 会移动的元素
    c.textBaseline = 'middle';
    for (let i = 0; i < A.length; i++) {
      if (i === POS) continue;
      const ex = left(x[i]);
      const moved = step >= 2 && i > POS;
      rr(c, ex, y0, bw, bh, 8);
      c.fillStyle = moved ? C.accentSoft : C.cell;
      c.fill();
      c.strokeStyle = moved ? C.accent : C.line;
      c.lineWidth = moved ? 1.5 : 1;
      c.stroke();
      c.fillStyle = C.text;
      c.font = `600 18px ${FONT}`;
      c.textAlign = 'center';
      c.fillText(String(A[i]), ex + bw / 2, y0 + bh / 2 + 1);
    }

    // 被删除的 33：最后画，删除时淡出
    if (gone < 0.99) {
      c.save();
      c.globalAlpha = 1 - gone;
      const ex = left(POS);
      rr(c, ex, y0, bw, bh, 8);
      c.fillStyle = step >= 1 ? C.dangerSoft : C.cell;
      c.fill();
      c.strokeStyle = step >= 1 ? C.danger : C.line;
      c.lineWidth = step >= 1 ? 1.5 : 1;
      c.stroke();
      c.fillStyle = C.text;
      c.font = `600 18px ${FONT}`;
      c.textAlign = 'center';
      c.textBaseline = 'middle';
      c.fillText('33', ex + bw / 2, y0 + bh / 2 + 1);
      if (step >= 1) {
        c.strokeStyle = C.danger;
        c.lineWidth = 2;
        c.beginPath();
        c.moveTo(ex + 10, y0 + bh / 2);
        c.lineTo(ex + bw - 10, y0 + bh / 2);
        c.stroke();
      }
      c.restore();
    }

    c.textBaseline = 'alphabetic';
    c.textAlign = 'center';
    c.fillStyle = C.dim;
    c.font = `12px ${FONT}`;
    const foot = [
      '① e = data[pos] = 33，先保存被删值',
      '② 下标 2 空出，等待后面的元素前移填补',
      '③ i 从 pos+1 到 length-1，data[i-1] = data[i]',
      '④ length-- 后等于 4，末尾位置作废'
    ][step];
    c.fillText(foot, w / 2, y0 + bh + 28);
  }

  function frame(dt) {
    let moving = false;
    const k = Math.min(1, dt * 10) || 0.35;
    for (let i = 0; i < A.length; i++) {
      if (i === POS) continue;
      const target = (step >= 2 && i > POS) ? i - 1 : i;
      const d = target - x[i];
      if (Math.abs(d) > 0.005) { x[i] += d * k; moving = true; }
      else x[i] = target;
    }
    const tg = step >= 1 ? 1 : 0;
    if (Math.abs(tg - gone) > 0.004) { gone += (tg - gone) * k; moving = true; }
    else gone = tg;
    draw();
    if (!moving) loop.pause();
  }

  loop = prism.animate(frame, { autoplay: false });
  scene.onResize(draw);

  function setStep(s) {
    step = Math.max(0, Math.min(3, s));
    slider.value = String(step);
    readout.textContent = `步骤 ${step} / 3`;
    caption.textContent = tips[step];
    prev.disabled = step === 0;
    next.disabled = step === 3;
    if (prism.reducedMotion) {
      for (let i = 0; i < A.length; i++) x[i] = (step >= 2 && i > POS) ? i - 1 : i;
      gone = step >= 1 ? 1 : 0;
      draw();
    } else {
      loop.play();
      loop.redraw();
    }
    prism.resize();
  }

  slider.addEventListener('input', () => setStep(Number(slider.value)));
  prev.addEventListener('click', () => setStep(step - 1));
  next.addEventListener('click', () => setStep(step + 1));

  setStep(0);
})();
</script>
```

## 6）查找元素
```cpp
int FindElem(SeqList* L, ElemType e)
{
	for(int i = 0; i < L->length; i++)
		if(L->data[i] == e)
			return i+1;
	
	return 0;
}
```

## 7）动态分配内存地址初始化
```cpp
typedef struct
{
	ElemType* data;
	int length
}SeqList;

SeqList* InitList()
{
	SeqList* L = (SeqList*) malloc (seizof(SeqList));
	L->data = (ElemType*) malloc (sizeof(ElemType) * MAXSIZE)；
	L->length = 0;
	return L;
}
```