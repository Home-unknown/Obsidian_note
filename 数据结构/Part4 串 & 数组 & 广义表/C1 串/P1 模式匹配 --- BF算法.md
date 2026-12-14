![[模式匹配.png]]

# 一. 查找
## 1) C 风格
`strstr(str, sub)` --- 查找 str 中 子串sub 第一次出现的位置
该函数返回 sub 首地址
该函数在 `<string.h>` 库中 
其他函数：`strlen()`  `strcpy()` 

```cpp
#include <stdio.h>
#include <string.h>
int main()
{
	char s1[] = "abcabaabcabc";
	char s2[] = "ba";
	printf("--> %p\n", strstr(s1, s2));
	
	for(int i = 0; i < (int)(sizeof(s1) / sizeof(s1[0])); i++)
		printf("%p\n", &s1[i]);

	return 0;
}
```

## 2) C++ 风格
STL标准模板库：`<string>`
返回子串第一个字符的下标
find当作成员函数调用

`int find(const string& str, int pos = 0) const;`			
查找 str 第一次出现位置，从 pos 开始查找	

`int rfind(const string& str, int pos = npos) const;`		
查找 str 最后一次位置，从 pos 开始查找	

```cpp
#include <iostream>
#include <string>
int main()
{
	std::string s1 = "abcabaabcabc";
	std::string s2 = "ba";
	std::cout << s1.find(s2) << std::endl;

	std::string s3 = "bc";
	std::cout << s1.rfind(s3) << std::endl;

	return 0;
}
```

# 二. BF算法
朴素匹配 --- 滑动窗口
双层 for 循环，时间复杂度：$O((n-m+1)*m)$

```cpp
#include <stdio.h>
#include <string.h>

int StringMatch(char* str, char* patten)
{
	int n = strlen(str); //计算 字符串 长度
	int m = strlen(patten); ////计算 模式串 长度
	
	for(int i = 0; i <= (n-m); i++)
	{
		int j = 0;
		for(; j < m; )
		{
			if(str[i] == patten[j]) { i++; j++; }
			else { i -= j; break; }
		}
		if(j == m) { return (i-j); }
	}
	
	return -1;
}

int main()
{
	char s1[] = "abcabaabcabc";
	char s2[] = "abaa";
	
	printf("%d", StringMatch(s1, s2));

	return 0;
}
```

## 动画

```viz
<div class="stage" style="height:380px;background:#fbfbfd;border:1px solid #e3e7ef">
  <canvas id="bf-canvas" width="780" height="360" style="position:absolute;left:0;top:0;width:100%;height:auto;display:block"></canvas>
  <div style="position:absolute;left:0;right:0;bottom:10px;display:flex;align-items:center;justify-content:center;gap:14px">
    <button id="bf-prev" type="button" aria-label="上一步" style="width:38px;height:38px;border-radius:50%;border:0;background:#b9bec7;color:#fff;font-size:14px;line-height:1;cursor:pointer;padding:0">&#9198;</button>
    <button id="bf-play" type="button" aria-label="播放" style="width:38px;height:38px;border-radius:50%;border:0;background:#b9bec7;color:#fff;font-size:14px;line-height:1;cursor:pointer;padding:0">&#9654;</button>
    <button id="bf-next" type="button" aria-label="下一步" style="width:38px;height:38px;border-radius:50%;border:0;background:#b9bec7;color:#fff;font-size:14px;line-height:1;cursor:pointer;padding:0">&#9197;</button>
    <span id="bf-readout" style="font-size:12px;color:#7a828f;margin-left:4px">0 / 9</span>
  </div>
</div>
<p class="caption" id="bf-caption"></p>
<script>
(function () {
  var FONT = getComputedStyle(document.body).fontFamily || 'sans-serif';
  var C = { line: '#2f3237', text: '#1f2328', sub: '#6b7280',
            ok: '#16a34a', okBg: '#dcfce7', bad: '#dc2626', badBg: '#fee2e2',
            blue: '#2563eb', red: '#dc2626' };

  var S = 'abcabaabcabc';          // 主串
  var P = 'abaa';                  // 模式串
  var CW = 54, CH = 44, GAP = 4, X0 = 64;
  var Y1 = 90, Y2 = 210;

  // i、j 是本步比较的两个下标；start 是本轮对齐位置；matched 是本轮已匹配长度
  var ST = [
    { i: 0, j: 0, start: 0, matched: 0, bad: false, done: false },
    { i: 0, j: 0, start: 0, matched: 1, bad: false, done: false },
    { i: 1, j: 1, start: 0, matched: 2, bad: false, done: false },
    { i: 2, j: 2, start: 0, matched: 2, bad: true,  done: false },
    { i: 1, j: 0, start: 1, matched: 0, bad: true,  done: false },
    { i: 2, j: 0, start: 2, matched: 0, bad: true,  done: false },
    { i: 3, j: 0, start: 3, matched: 1, bad: false, done: false },
    { i: 4, j: 1, start: 3, matched: 2, bad: false, done: false },
    { i: 5, j: 2, start: 3, matched: 3, bad: false, done: false },
    { i: 6, j: 3, start: 3, matched: 4, bad: false, done: true }
  ];

  var tips = [
    'i = 0，j = 0：模式串第 0 位对齐主串第 0 位，开始比较。',
    'str[0] = a 与 pat[0] = a 相等：i、j 都后移。',
    'str[1] = b 与 pat[1] = b 相等：i、j 继续后移。',
    'str[2] = c 与 pat[2] = a 不相等：本轮失败，j 归 0，i 回到本轮起点 0 再加 1，从 i = 1 重新开始。',
    'i = 1：str[1] = b 与 pat[0] = a 不相等：i 后移到 2。',
    'i = 2：str[2] = c 与 pat[0] = a 不相等：i 后移到 3。',
    'i = 3：str[3] = a 与 pat[0] = a 相等，匹配长度变成 1。',
    'str[4] = b 与 pat[1] = b 相等，匹配长度变成 2。',
    'str[5] = a 与 pat[2] = a 相等，匹配长度变成 3。',
    'str[6] = a 与 pat[3] = a 相等，j == m：匹配成功，返回起点 3。'
  ];

  var caption = document.getElementById('bf-caption');
  var readout = document.getElementById('bf-readout');
  var prevBtn = document.getElementById('bf-prev');
  var nextBtn = document.getElementById('bf-next');
  var playBtn = document.getElementById('bf-play');
  var canvas = document.getElementById('bf-canvas');
  var c = canvas.getContext('2d');

  var step = 0, playing = false, timer = null;

  function cell(x, y, ch, mode) {
    c.fillStyle = mode === 'ok' ? C.okBg : (mode === 'bad' ? C.badBg : '#ffffff');
    c.fillRect(x, y, CW, CH);
    c.strokeStyle = mode === 'ok' ? C.ok : (mode === 'bad' ? C.bad : '#9aa3b2');
    c.lineWidth = mode ? 2 : 1;
    c.strokeRect(x, y, CW, CH);
    c.fillStyle = C.text;
    c.font = '500 19px ' + FONT;
    c.textAlign = 'center';
    c.textBaseline = 'middle';
    c.fillText(ch, x + CW / 2, y + CH / 2 + 1);
  }

  function draw() {
    c.clearRect(0, 0, 780, 320);
    var st = ST[step];

    c.fillStyle = C.sub;
    c.font = '12px ' + FONT;
    c.textAlign = 'left';
    c.textBaseline = 'middle';
    c.fillText('字符串 S', 8, Y1 + CH / 2);
    c.fillText('模式串 P', 8, Y2 + CH / 2);

    // i 箭头：在字符串上方，指向 str[i]
    var ix = X0 + st.i * (CW + GAP) + CW / 2;
    c.fillStyle = C.blue;
    c.font = '600 13px ' + FONT;
    c.textAlign = 'center';
    c.textBaseline = 'alphabetic';
    c.fillText('i', ix, 48);
    c.strokeStyle = C.blue;
    c.lineWidth = 1.6;
    c.beginPath();
    c.moveTo(ix, 56);
    c.lineTo(ix, 76);
    c.stroke();
    c.beginPath();
    c.moveTo(ix, 84);
    c.lineTo(ix - 5, 75);
    c.lineTo(ix + 5, 75);
    c.closePath();
    c.fill();

    // j 箭头：在模式串下方，指向 pat[j]
    var jx = X0 + (st.start + st.j) * (CW + GAP) + CW / 2;
    c.fillStyle = C.red;
    c.font = '600 13px ' + FONT;
    c.textBaseline = 'alphabetic';
    c.fillText('j', jx, 312);
    c.strokeStyle = C.red;
    c.beginPath();
    c.moveTo(jx, 296);
    c.lineTo(jx, 268);
    c.stroke();
    c.beginPath();
    c.moveTo(jx, 260);
    c.lineTo(jx - 5, 269);
    c.lineTo(jx + 5, 269);
    c.closePath();
    c.fill();

    // 主串
    for (var k = 0; k < S.length; k++) {
      var x = X0 + k * (CW + GAP);
      var mode = '';
      if (st.done && k >= st.start && k < st.start + P.length) mode = 'ok';
      cell(x, Y1, S[k], mode);
    }

    // 模式串（对齐到 start）
    for (var q = 0; q < P.length; q++) {
      var px = X0 + (st.start + q) * (CW + GAP);
      var pm = '';
      if (st.done) pm = 'ok';
      else if (q < st.matched) pm = 'ok';
      else if (st.bad && q === st.j) pm = 'bad';
      cell(px, Y2, P[q], pm);
    }

    // 本轮失败时下方提示
    if (st.bad) {
      c.fillStyle = C.bad;
      c.font = '13px ' + FONT;
      c.textAlign = 'center';
      c.fillText('不匹配，模式串右移一位', 390, 300);
    }

    if (st.done) {
      c.fillStyle = C.ok;
      c.font = '600 20px ' + FONT;
      c.textAlign = 'center';
      c.textBaseline = 'middle';
      c.fillText('匹配成功：返回 3', 390, 300);
    }
  }

  function stopPlay() {
    if (timer) { clearInterval(timer); timer = null; }
    playing = false;
    playBtn.innerHTML = '&#9654;';
    playBtn.setAttribute('aria-label', '播放');
  }

  function startPlay() {
    if (step >= 9) setStep(0);
    stopPlay();
    playing = true;
    playBtn.innerHTML = '&#9208;';
    playBtn.setAttribute('aria-label', '暂停');
    timer = setInterval(function () {
      if (step >= 9) { stopPlay(); return; }
      setStep(step + 1, true);
    }, 1300);
  }

  function setStep(s, auto) {
    if (!auto) stopPlay();
    step = Math.max(0, Math.min(9, s));
    readout.textContent = step + ' / 9';
    caption.textContent = tips[step];
    prevBtn.style.opacity = step === 0 ? '0.45' : '1';
    nextBtn.style.opacity = step === 9 ? '0.45' : '1';
    draw();
  }

  prevBtn.addEventListener('click', function () { setStep(step - 1); });
  nextBtn.addEventListener('click', function () { setStep(step + 1); });
  playBtn.addEventListener('click', function () { if (playing) stopPlay(); else startPlay(); });

  setStep(0);
})();
</script>
```