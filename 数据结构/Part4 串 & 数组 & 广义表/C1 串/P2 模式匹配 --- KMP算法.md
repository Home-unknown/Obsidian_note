# 一. KMP算法
KMP (Knuth, Morris, Pratt)

基于模式串确定 next 数组
利用 next 数组 完成字符串匹配
在匹配过程中，发生字符不匹配情况时，next 数组用来帮助确定下一次的匹配位置

## 1）确定 next 数组
遍历模式串，获取每个字符前面内容，根据前、后缀相同的最大长度填写对应 next 中的值
### 动画

```viz
<div class="stage" style="height:380px;background:#fbfbfd;border:1px solid #e3e7ef">
  <canvas id="nx-canvas" width="780" height="360" style="position:absolute;left:0;top:0;width:100%;height:auto;display:block"></canvas>
  <div style="position:absolute;left:0;right:0;bottom:10px;display:flex;align-items:center;justify-content:center;gap:14px">
    <button id="nx-prev" type="button" aria-label="上一步" style="width:38px;height:38px;border-radius:50%;border:0;background:#b9bec7;color:#fff;font-size:14px;line-height:1;cursor:pointer;padding:0">&#9198;</button>
    <button id="nx-play" type="button" aria-label="播放" style="width:38px;height:38px;border-radius:50%;border:0;background:#b9bec7;color:#fff;font-size:14px;line-height:1;cursor:pointer;padding:0">&#9654;</button>
    <button id="nx-next" type="button" aria-label="下一步" style="width:38px;height:38px;border-radius:50%;border:0;background:#b9bec7;color:#fff;font-size:14px;line-height:1;cursor:pointer;padding:0">&#9197;</button>
    <span id="nx-readout" style="font-size:12px;color:#7a828f;margin-left:4px">0 / 6</span>
  </div>
</div>
<p class="caption" id="nx-caption"></p>
<script>(function () {
  var FONT = getComputedStyle(document.body).fontFamily || 'sans-serif';
  var C = { line: '#2f3237', text: '#1f2328', sub: '#6b7280', cur: '#f5a623' };
  var P = 'abaabc';
  var NEXT = [-1, 0, 0, 1, 1, 2];

  var ST = [
    { i: 0, before: '', pre: '', suf: '' },
    { i: 1, before: 'a', pre: '', suf: '' },
    { i: 2, before: 'ab', pre: 'a', suf: 'b' },
    { i: 3, before: 'aba', pre: 'a', suf: 'a' },
    { i: 4, before: 'abaa', pre: 'a', suf: 'a' },
    { i: 5, before: 'abaab', pre: 'ab', suf: 'ab' }
  ];
  var tips = [
    '初始：next 数组还空着，从下标 0 开始逐个填写。',
    '下标 0：前面没有内容，规定 next[0] = -1。',
    '下标 1：前面内容是 "a"，没有真前缀和真后缀，next[1] = 0。',
    '下标 2：前面内容 "ab"，前缀 "a" 与后缀 "b" 不相等，next[2] = 0。',
    '下标 3：前面内容 "aba"，前缀 "a" 与后缀 "a" 相等，最长公共前后缀长度是 1，next[3] = 1。',
    '下标 4：前面内容 "abaa"，最长公共前后缀还是 "a"，next[4] = 1。',
    '下标 5：前面内容 "abaab"，最长公共前后缀是 "ab"，next[5] = 2。'
  ];

  var caption = document.getElementById('nx-caption');
  var readout = document.getElementById('nx-readout');
  var prevBtn = document.getElementById('nx-prev');
  var nextBtn = document.getElementById('nx-next');
  var playBtn = document.getElementById('nx-play');
  var canvas = document.getElementById('nx-canvas');
  var c = canvas.getContext('2d');

  var step = 0, playing = false, timer = null;
  var CW = 46, CH = 44, GAP = 2;
  var PX = 110, NX = 460, Y = 60;

  function box(x, y, w, h, ch, fill, stroke, fg, size) {
    if (fill) { c.fillStyle = fill; c.fillRect(x, y, w, h); }
    c.strokeStyle = stroke;
    c.lineWidth = 1.2;
    c.strokeRect(x, y, w, h);
    c.fillStyle = fg;
    c.font = '500 ' + (size || 17) + 'px ' + FONT;
    c.textAlign = 'center';
    c.textBaseline = 'middle';
    c.fillText(ch, x + w / 2, y + h / 2 + 1);
  }

  function draw() {
    c.clearRect(0, 0, 780, 360);
    var idx = step - 1;
    var st = idx >= 0 ? ST[idx] : null;

    c.fillStyle = C.sub;
    c.font = '11px ' + FONT;
    c.textAlign = 'left';
    c.textBaseline = 'middle';
    c.fillText('遍历模式串，求每个字符前面内容的最长公共前后缀，填入 next', 40, 24);

    c.font = '13px ' + FONT;
    c.textAlign = 'right';
    c.fillText('模式串', 100, Y + CH / 2);
    c.fillText('next数组', NX - 8, Y + CH / 2);

    // 模式串
    for (var k = 0; k < P.length; k++) {
      var x = PX + k * (CW + GAP);
      var isCur = k === idx;
      box(x, Y, CW, CH, P[k],
          isCur ? C.cur : '#ffffff',
          isCur ? '#d97706' : '#9aa3b2',
          isCur ? '#ffffff' : C.text);
      c.fillStyle = C.sub;
      c.font = '10px ' + FONT;
      c.textAlign = 'center';
      c.textBaseline = 'middle';
      c.fillText(String(k), x + CW / 2, Y + CH + 14);
    }

    // next 数组：第 0 步全空，之后逐格填入
    for (var q = 0; q < P.length; q++) {
      var nx = NX + q * (CW + GAP);
      var filled = q < step;
      var val = filled ? String(NEXT[q]) : '';
      box(nx, Y, CW, CH, val,
          filled ? '#ffffff' : '#f5f6f9',
          q === idx ? C.cur : '#9aa3b2',
          filled ? C.text : C.sub);
    }

    // 左侧文字信息
    var lines = [
      ['下标值：', st ? String(st.i) : ''],
      ['前面内容：', st ? st.before : ''],
      ['前缀：', st ? st.pre : ''],
      ['后缀：', st ? st.suf : '']
    ];
    for (var r = 0; r < lines.length; r++) {
      var ly = 150 + r * 44;
      c.fillStyle = C.sub;
      c.font = '14px ' + FONT;
      c.textAlign = 'left';
      c.textBaseline = 'middle';
      c.fillText(lines[r][0], 40, ly);
      c.fillStyle = C.text;
      c.font = '500 15px ' + FONT;
      c.fillText(lines[r][1], 140, ly);
    }
  }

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
    readout.textContent = step + ' / 6';
    caption.textContent = tips[step];
    prevBtn.style.opacity = step === 0 ? '0.45' : '1';
    nextBtn.style.opacity = step === 6 ? '0.45' : '1';
    draw();
  }

  prevBtn.addEventListener('click', function () { setStep(step - 1); });
  nextBtn.addEventListener('click', function () { setStep(step + 1); });
  playBtn.addEventListener('click', function () { if (playing) stopPlay(); else startPlay(); });

  setStep(0);
})();</script>
```

## 2）匹配
### 动画

```viz
<div class="stage" style="height:380px;background:#fbfbfd;border:1px solid #e3e7ef">
  <canvas id="km-canvas" width="780" height="360" style="position:absolute;left:0;top:0;width:100%;height:auto;display:block"></canvas>
  <div style="position:absolute;left:0;right:0;bottom:10px;display:flex;align-items:center;justify-content:center;gap:14px">
    <button id="km-prev" type="button" aria-label="上一步" style="width:38px;height:38px;border-radius:50%;border:0;background:#b9bec7;color:#fff;font-size:14px;line-height:1;cursor:pointer;padding:0">&#9198;</button>
    <button id="km-play" type="button" aria-label="播放" style="width:38px;height:38px;border-radius:50%;border:0;background:#b9bec7;color:#fff;font-size:14px;line-height:1;cursor:pointer;padding:0">&#9654;</button>
    <button id="km-next" type="button" aria-label="下一步" style="width:38px;height:38px;border-radius:50%;border:0;background:#b9bec7;color:#fff;font-size:14px;line-height:1;cursor:pointer;padding:0">&#9197;</button>
    <span id="km-readout" style="font-size:12px;color:#7a828f;margin-left:4px">0 / 10</span>
  </div>
</div>
<p class="caption" id="km-caption"></p>
<script>
(function () {
  var FONT = getComputedStyle(document.body).fontFamily || 'sans-serif';
  var C = { line: '#2f3237', text: '#1f2328', sub: '#6b7280',
            green: '#22c55e', red: '#ef4444', cur: '#f5a623' };
  var S = 'abaabaabacaccaabaabcc';
  var P = 'abaabc';
  var NEXT = [-1, 0, 0, 1, 1, 2];

  var ST = [
    { p: 0, k: 0, j: 0, ok: false, blank: true },
    { p: 0, k: 5, j: 5, ok: false },
    { p: 3, k: 5, j: 5, ok: false },
    { p: 6, k: 3, j: 3, ok: false },
    { p: 8, k: 1, j: 1, ok: false },
    { p: 9, k: 0, j: 0, ok: false },
    { p: 10, k: 1, j: 1, ok: false },
    { p: 11, k: 0, j: 0, ok: false },
    { p: 12, k: 0, j: 0, ok: false },
    { p: 13, k: 1, j: 1, ok: false },
    { p: 14, k: 6, j: 6, ok: true }
  ];
  var tips = [
    '准备开始：模式串暂不比较，next 数组已经就绪；下一步从 p=0 开始逐字符比较。',
    '从 p=0 开始：a b a a b 五个字符匹配，j=5 时 P[5]="c" 与 S[5]="a" 失配。',
    'j=next[5]=2，模式串右移到 p=3；又匹配 5 个，S[8]="a" 与 P[5]="c" 失配。',
    'next[5]=2，右移到 p=6；S[9]="c" 与 P[3]="a" 失配，next[3]=1。',
    '右移到 p=8；S[9]="c" 与 P[1]="b" 失配，next[1]=0。',
    '右移到 p=9；S[9]="c" 与 P[0]="a" 失配，next[0]=-1，主串指针 i 后移。',
    'p=10：S[10]="a" 匹配，S[11]="c" 与 P[1]="b" 失配，next[1]=0。',
    'p=11：S[11]="c" 与 P[0]="a" 失配，next[0]=-1，i 后移。',
    'p=12：S[12]="c" 与 P[0]="a" 失配，i 后移。',
    'p=13：S[13]="a" 匹配，S[14]="a" 与 P[1]="b" 失配，next[1]=0。',
    'p=14：a b a a b c 全部匹配，返回下标 14。'
  ];

  var caption = document.getElementById('km-caption');
  var readout = document.getElementById('km-readout');
  var prevBtn = document.getElementById('km-prev');
  var nextBtn = document.getElementById('km-next');
  var playBtn = document.getElementById('km-play');
  var canvas = document.getElementById('km-canvas');
  var c = canvas.getContext('2d');

  var step = 0, playing = false, timer = null;
  var CW = 31, X0 = 70;
  var SY = 50, SH = 30, PY = 112, PH = 34, NY = 186, NH = 34;

  function cell(x, y, w, h, ch, fill, stroke, fg, size) {
    if (fill) { c.fillStyle = fill; c.fillRect(x, y, w, h); }
    c.strokeStyle = stroke;
    c.lineWidth = 1.1;
    c.strokeRect(x, y, w, h);
    c.fillStyle = fg;
    c.font = '500 ' + (size || 16) + 'px ' + FONT;
    c.textAlign = 'center';
    c.textBaseline = 'middle';
    c.fillText(ch, x + w / 2, y + h / 2 + 1);
  }

  function label(t, y) {
    c.fillStyle = C.sub;
    c.font = '12px ' + FONT;
    c.textAlign = 'right';
    c.textBaseline = 'middle';
    c.fillText(t, 60, y);
  }

  function draw() {
    c.clearRect(0, 0, 780, 360);
    var st = ST[step];

    label('字符串', SY + SH / 2);
    label('模式串', PY + PH / 2);
    label('next', NY + NH / 2);

    // 字符串
    for (var i = 0; i < S.length; i++) {
      var x = X0 + i * CW;
      cell(x, SY, CW, SH, S[i], '#ffffff', '#9aa3b2', C.text, 15);
      c.fillStyle = C.sub;
      c.font = '9px ' + FONT;
      c.textAlign = 'center';
      c.textBaseline = 'middle';
      c.fillText('[' + i + ']', x + CW / 2, SY - 10);
    }

    // 模式串（按 p 平移）
    for (var j = 0; j < P.length; j++) {
      var px = X0 + (st.p + j) * CW;
      var done = j < st.k;
      var bad = !st.ok && j === st.k;
      cell(px, PY, CW, PH, P[j],
          done ? '#dcfce7' : (bad ? '#fee2e2' : '#ffffff'),
          bad ? C.red : (done ? C.green : '#9aa3b2'),
          bad ? C.red : C.text, 15);
      c.fillStyle = C.sub;
      c.font = '9px ' + FONT;
      c.textAlign = 'center';
      c.fillText('[' + j + ']', px + CW / 2, PY + PH + 10);
    }

    // 比较刻度：绿=已匹配，红=失配
    for (var g = 0; g < st.k; g++) {
      var gx = X0 + (st.p + g) * CW + CW / 2;
      c.strokeStyle = C.green;
      c.lineWidth = 3;
      c.beginPath(); c.moveTo(gx, SY + SH + 2); c.lineTo(gx, PY - 2); c.stroke();
    }
    if (!st.ok) {
      var rx = X0 + (st.p + st.k) * CW + CW / 2;
      c.strokeStyle = C.red;
      c.lineWidth = 3;
      c.beginPath(); c.moveTo(rx, SY + SH + 2); c.lineTo(rx, PY - 2); c.stroke();
    }

    // next 数组
    for (var q = 0; q < P.length; q++) {
      var nx = X0 + q * CW;
      var hl = !st.ok && !st.blank && q === st.j;
      cell(nx, NY, CW, NH, String(NEXT[q]),
          hl ? '#fff7e6' : '#ffffff',
          hl ? C.cur : '#9aa3b2',
          C.text, 15);
      c.fillStyle = C.sub;
      c.font = '9px ' + FONT;
      c.textAlign = 'center';
      c.fillText('[' + q + ']', nx + CW / 2, NY + NH + 10);
    }

    if (st.ok) {
      c.fillStyle = C.green;
      c.font = '600 14px ' + FONT;
      c.textAlign = 'left';
      c.textBaseline = 'middle';
      c.fillText('匹配成功，返回 ' + st.p, X0 + 6 * CW + 40, NY + NH / 2);
    }
  }

  function stopPlay() {
    if (timer) { clearInterval(timer); timer = null; }
    playing = false;
    playBtn.innerHTML = '&#9654;';
    playBtn.setAttribute('aria-label', '播放');
  }

  function startPlay() {
    if (step >= 10) setStep(0);
    stopPlay();
    playing = true;
    playBtn.innerHTML = '&#9208;';
    playBtn.setAttribute('aria-label', '暂停');
    timer = setInterval(function () {
      if (step >= 10) { stopPlay(); return; }
      setStep(step + 1, true);
    }, 1500);
  }

  function setStep(s, auto) {
    if (!auto) stopPlay();
    step = Math.max(0, Math.min(10, s));
    readout.textContent = step + ' / 10';
    caption.textContent = tips[step];
    prevBtn.style.opacity = step === 0 ? '0.45' : '1';
    nextBtn.style.opacity = step === 10 ? '0.45' : '1';
    draw();
  }

  prevBtn.addEventListener('click', function () { setStep(step - 1); });
  nextBtn.addEventListener('click', function () { setStep(step + 1); });
  playBtn.addEventListener('click', function () { if (playing) stopPlay(); else startPlay(); });

  setStep(0);
})();
</script>
```

## 3）代码
```cpp
#include <stdio.h>
#include <string.h>

void GetNext(char* patten, int next[])
{
	int m = strlen(patten);
	int i = 0;      // 当前要填 next[i+1] 的位置
	int j = -1;     // 最长相等前后缀的长度

	next[0] = -1;

	while(i < m - 1)
	{
		if(j == -1 || patten[i] == patten[j])
		{
			i++;
			j++;
			next[i] = j;
		}
		else
		{
			j = next[j];
		}
	}
}

int KMP(char* str, char* patten)
{
	int n = strlen(str); //计算 字符串 长度
	int m = strlen(patten); //计算 模式串 长度
	
	int i = 0; //主串指针
	int j = 0; //模式串指针
	int next[100] = { 0 };
	GetNext(patten, next);
	
	while(i < n && j < m)
	{
		if(j == -1 || str[i] == patten[j]) { i++; j++; }
		else { j = next[j]; }
	}
	
	if(j == m) return (i-j);
	else return -1;
}

int main()
{
	char s1[] = "abaabaabacacaabaabcc";
	char s2[] = "abaabc";
	
	printf("%d", KMP(s1, s2));

	return 0;
}
```
