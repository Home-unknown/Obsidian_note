Robert Clay Prim Ⅲ (1921-2021)

最小生成树（Prim 算法）

## 1）动画
### 动画1 --- 图
> 从 A 出发，每次选“树内到树外”权值最小的边；

```viz
<div class="stage" style="height:340px;background:#fbfbfd;border:1px solid #e3e7ef">
  <canvas id="pm-canvas" width="820" height="520" style="display:block;width:100%;max-width:820px;margin:0 auto;height:auto"></canvas>
  <div style="position:absolute;left:0;right:0;bottom:8px;display:flex;align-items:center;justify-content:center;gap:10px">
    <button id="pm-prev" type="button" aria-label="上一步" style="width:34px;height:34px;border-radius:50%;border:0;background:#b9bec7;color:#fff;font-size:12px;line-height:1;cursor:pointer;padding:0">&#9198;</button>
    <button id="pm-play" type="button" aria-label="播放" style="width:34px;height:34px;border-radius:50%;border:0;background:#b9bec7;color:#fff;font-size:12px;line-height:1;cursor:pointer;padding:0">&#9654;</button>
    <button id="pm-next" type="button" aria-label="下一步" style="width:34px;height:34px;border-radius:50%;border:0;background:#b9bec7;color:#fff;font-size:12px;line-height:1;cursor:pointer;padding:0">&#9197;</button>
    
    
<span id="pm-readout" style="font-size:12px;color:#7a828f;margin-left:2px">1 / 9</span>
  </div>
</div>
<script>
(function () {
  var canvas = document.getElementById('pm-canvas');
  var ctx = canvas.getContext('2d');
  var readout = document.getElementById('pm-readout');
  var prevBtn = document.getElementById('pm-prev');
  var playBtn = document.getElementById('pm-play');
  var nextBtn = document.getElementById('pm-next');

  var N = ['A','B','C','D','E','F','G','H','I'];
  var P = { A:[280,85], B:[135,145], C:[125,360], D:[425,370], E:[570,325], F:[500,120], G:[350,145], H:[470,235], I:[260,275] };
  var E = [
    ['A','B',10],['A','F',11],['B','C',18],['B','G',16],['B','I',12],
    ['C','D',22],['C','I',8],['D','E',20],['D','G',24],['D','H',16],['G','H',19],
    ['D','I',21],['E','F',26],['E','H',7],['F','G',17]
  ];
  var ORDER = ['A','B','F','I','C','G','H','E','D'];
  var STEPS = [
    { sel:[], det:[], cand:[] },
    { sel:['A'], det:[], cand:['AB','AF'] },
    { sel:['A','B'], det:['AB'], cand:['AF','BG','BC','BI'] },
    { sel:['A','B','F'], det:['AB','AF'], cand:['BG','BC','BI','FG','EF'] },
    { sel:['A','B','F','I'], det:['AB','AF','BI'], cand:['BG','BC','FG','EF','DI','CI'] },
    { sel:['A','B','F','I','C'], det:['AB','AF','BI','CI'], cand:['BG','FG','EF','CD','DI'] },
    { sel:['A','B','F','I','C','G'], det:['AB','AF','BI','CI','BG'], cand:['EF','CD','DI','GH','DG'] },
    { sel:['A','B','F','I','C','G','H'], det:['AB','AF','BI','CI','BG','GH'], cand:['EF','CD','DI','DG','DE','EH','DH'] },
    { sel:['A','B','F','I','C','G','H','E'], det:['AB','AF','BI','CI','BG','GH','EH'], cand:['CD','DI','DG','DE','DH'] },
    { sel:['A','B','F','I','C','G','H','E','D'], det:['AB','AF','BI','CI','BG','GH','EH','DH'], cand:[] }
  ];
  var C = { line:'#2f3237', orange:'#f08c00', dash:'#e8a33d', red:'#e63946', text:'#1f2328' };
  var R = 20;
  var step = 0, timer = null;

  function key(a,b) { return a < b ? a+b : b+a; }
  function isSel(name, s) { return STEPS[s].sel.indexOf(name) >= 0; }
  function edgeState(a, b, s) {
    var k = key(a,b);
    if (STEPS[s].det.indexOf(k) >= 0) return 'det';
    if (STEPS[s].cand.indexOf(k) >= 0) return 'cand';
    return 'none';
  }

  function drawDash(x1, y1, x2, y2, color) {
    ctx.save();
    ctx.strokeStyle = color; ctx.lineWidth = 2; ctx.setLineDash([7, 6]);
    ctx.beginPath(); ctx.moveTo(x1, y1); ctx.lineTo(x2, y2); ctx.stroke();
    ctx.restore();
  }

  function paint() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);
    var s = STEPS[step];

    for (var i = 0; i < E.length; i++) {
      var a = E[i][0], b = E[i][1], w = E[i][2];
      var pa = P[a], pb = P[b];
      var st = edgeState(a, b, step);
      var dx = pb[0]-pa[0], dy = pb[1]-pa[1], len = Math.sqrt(dx*dx+dy*dy) || 1;
      var ux = dx/len, uy = dy/len;
      var x1 = pa[0]+ux*(R+2), y1 = pa[1]+uy*(R+2), x2 = pb[0]-ux*(R+2), y2 = pb[1]-uy*(R+2);
      if (st === 'det') {
        ctx.strokeStyle = C.red; ctx.lineWidth = 2.6; ctx.setLineDash([]);
        ctx.beginPath(); ctx.moveTo(x1, y1); ctx.lineTo(x2, y2); ctx.stroke();
      } else {
        drawDash(x1, y1, x2, y2, st === 'cand' ? C.dash : C.line);
      }
      var mx = (pa[0]+pb[0])/2, my = (pa[1]+pb[1])/2;
      ctx.font = 'bold 13px sans-serif'; ctx.textAlign = 'center'; ctx.textBaseline = 'middle';
      ctx.fillStyle = st === 'det' ? C.red : (st === 'cand' ? C.dash : C.text);
      ctx.fillText(String(w), mx + uy*10, my - ux*10);
    }

    for (var n = 0; n < N.length; n++) {
      var name = N[n], p = P[name];
      ctx.beginPath(); ctx.arc(p[0], p[1], R, 0, Math.PI*2);
      ctx.fillStyle = isSel(name, step) ? C.orange : '#ffffff';
      ctx.fill();
      ctx.strokeStyle = '#3a3f47'; ctx.lineWidth = 1.6; ctx.stroke();
      ctx.fillStyle = '#1f2328'; ctx.font = 'bold 15px sans-serif';
      ctx.textAlign = 'center'; ctx.textBaseline = 'middle';
      ctx.fillText(name, p[0], p[1] + 1);
    }

    var lx = 620, ly = 30;
    ctx.setLineDash([7,6]); ctx.strokeStyle = C.line; ctx.lineWidth = 2;
    ctx.beginPath(); ctx.moveTo(lx, ly); ctx.lineTo(lx+56, ly); ctx.stroke();
    ctx.setLineDash([7,6]); ctx.strokeStyle = C.dash;
    ctx.beginPath(); ctx.moveTo(lx, ly+34); ctx.lineTo(lx+56, ly+34); ctx.stroke();
    ctx.setLineDash([]); ctx.strokeStyle = C.red; ctx.lineWidth = 2.6;
    ctx.beginPath(); ctx.moveTo(lx, ly+68); ctx.lineTo(lx+56, ly+68); ctx.stroke();
    ctx.fillStyle = C.text; ctx.textAlign = 'left'; ctx.font = '13px sans-serif';
    ctx.fillText('未走路径', lx+68, ly+1);
    ctx.fillText('待选路径', lx+68, ly+35);
    ctx.fillText('确定路径', lx+68, ly+69);

    ctx.textAlign = 'left'; ctx.fillStyle = '#5b6470'; ctx.font = '13px sans-serif';
    var msg = '初始：所有边都是“未走”，树中只有起点。';
    if (step === STEPS.length - 1) msg = '9 个结点全部并入，最小生成树完成，总权值 10+11+12+8+16+19+7+16 = 99。';
    else if (step === 1) msg = '选择 A 作为起点，A 变橙；A-B(10)、A-F(11) 成为待选边。';
    else if (step > 1) msg = '选待选边中权值最小的一条，把新结点并入树：' + ORDER[step-1] + '，边变红，继续更新待选边。';
    ctx.fillText(msg, 12, 24);

    readout.textContent = (step + 1) + ' / ' + STEPS.length;
    prevBtn.style.opacity = step === 0 ? '0.45' : '1';
    nextBtn.style.opacity = step === STEPS.length - 1 ? '0.45' : '1';
  }

  function go(next) {
    if (next < 0 || next > STEPS.length - 1 || next === step) return;
    step = next; paint();
  }
  function stopPlay() { if (timer) { clearInterval(timer); timer = null; } playBtn.innerHTML = '&#9654;'; }
  function startPlay() {
    stopPlay(); if (step >= STEPS.length-1) go(0);
    playBtn.innerHTML = '&#10074;&#10074;';
    timer = setInterval(function () { if (step >= STEPS.length-1) { stopPlay(); return; } go(step+1); }, 1600);
  }
  prevBtn.addEventListener('click', function () { stopPlay(); go(step-1); });
  nextBtn.addEventListener('click', function () { stopPlay(); go(step+1); });
  playBtn.addEventListener('click', function () { if (timer) stopPlay(); else startPlay(); });

  paint();
})();
</script>
```


### 动画2 --- 邻接矩阵与 lowcost/adjvex 表

矩阵里 `∞` 表示不直接相连；下面两行是当前的 `lowcost` 与 `adjvex`。橙色行列是刚并入树的顶点，橙色底是这一轮被更新的值。

```viz
<div class="stage" style="height:420px;background:#fbfbfd;border:1px solid #e3e7ef">
  <canvas id="pm2-canvas" width="780" height="600" style="display:block;width:100%;max-width:780px;margin:0 auto;height:auto"></canvas>
  <div style="position:absolute;left:0;right:0;bottom:8px;display:flex;align-items:center;justify-content:center;gap:10px">
    <button id="pm2-prev" type="button" aria-label="上一步" style="width:34px;height:34px;border-radius:50%;border:0;background:#b9bec7;color:#fff;font-size:12px;line-height:1;cursor:pointer;padding:0">&#9198;</button>
    <button id="pm2-play" type="button" aria-label="播放" style="width:34px;height:34px;border-radius:50%;border:0;background:#b9bec7;color:#fff;font-size:12px;line-height:1;cursor:pointer;padding:0">&#9654;</button>
    <button id="pm2-next" type="button" aria-label="下一步" style="width:34px;height:34px;border-radius:50%;border:0;background:#b9bec7;color:#fff;font-size:12px;line-height:1;cursor:pointer;padding:0">&#9197;</button>
    <span id="pm2-readout" style="font-size:12px;color:#7a828f;margin-left:2px">1 / 9</span>
  </div>
</div>
<script>
(function () {
  var cv = document.getElementById('pm2-canvas');
  var g = cv.getContext('2d');
  var readout = document.getElementById('pm2-readout');
  var prevBtn = document.getElementById('pm2-prev');
  var playBtn = document.getElementById('pm2-play');
  var nextBtn = document.getElementById('pm2-next');

  var V = ['A','B','C','D','E','F','G','H','I'];
  var INF = 32767;
  var M = [
    [0,10,INF,INF,INF,11,INF,INF,INF],
    [10,0,18,INF,INF,INF,16,INF,12],
    [INF,18,0,22,INF,INF,INF,INF,8],
    [INF,INF,22,0,20,INF,24,16,21],
    [INF,INF,INF,20,0,26,INF,7,INF],
    [11,INF,INF,INF,26,0,17,INF,INF],
    [INF,16,INF,24,INF,17,0,19,INF],
    [INF,INF,INF,16,7,INF,INF,0,INF],
    [INF,12,8,21,INF,INF,INF,INF,0]
  ];
  var ORDER = ['B','F','I','C','G','H','E','D'];
  var DATA = [
    { low:[0,10,INF,INF,INF,11,INF,INF,INF], adj:[0,0,0,0,0,0,0,0,0], pick:-1 },
    { low:[0,0,18,INF,INF,11,16,INF,12], adj:[0,0,1,0,0,0,1,0,1], pick:1 },
    { low:[0,0,18,INF,26,0,16,INF,12], adj:[0,0,1,0,5,0,1,0,1], pick:5 },
    { low:[0,0,8,21,26,0,16,INF,0], adj:[0,0,8,8,5,0,1,0,1], pick:8 },
    { low:[0,0,0,21,26,0,16,INF,0], adj:[0,0,8,8,5,0,1,0,1], pick:2 },
    { low:[0,0,0,21,26,0,0,19,0], adj:[0,0,8,8,5,0,1,6,1], pick:6 },
    { low:[0,0,0,16,7,0,0,0,0], adj:[0,0,8,7,7,0,1,6,1], pick:7 },
    { low:[0,0,0,16,0,0,0,0,0], adj:[0,0,8,7,7,0,1,6,1], pick:4 },
    { low:[0,0,0,0,0,0,0,0,0], adj:[0,0,8,7,7,0,1,6,1], pick:3 }
  ];
  var X = 120, Y = 92, CW = 46, CH = 29;
  var DIV = Y + 9*CH + 14, LY = DIV + 16;
  var step = 0, timer = null;

  function paint() {
    g.clearRect(0, 0, cv.width, cv.height);
    var d = DATA[step], prev = step > 0 ? DATA[step-1] : null;
    var row = d.pick;

    g.textAlign = 'left'; g.textBaseline = 'middle';
    g.fillStyle = '#1f2328'; g.font = 'bold 14px sans-serif';
    g.fillText('邻接矩阵（格子是边权，∞ 表示不直接相连）', 16, 26);
    g.fillStyle = '#6b7280'; g.font = '12px sans-serif';
    g.fillText('下方两行：lowcost = 树内到该顶点的最小边权；adjvex = 这条边在树内的端点', 16, 50);
    g.textAlign = 'center';
    for (var j = 0; j < 9; j++) {
      g.fillStyle = j === row ? '#e8590c' : '#1f2328';
      g.font = 'bold 13px sans-serif';
      g.fillText(V[j], X + j*CW + CW/2, Y - 16);
    }
    for (var i = 0; i < 9; i++) {
      g.textAlign = 'right'; g.fillStyle = i === row ? '#e8590c' : '#1f2328';
      g.font = 'bold 13px sans-serif';
      g.fillText(V[i], X - 10, Y + i*CH + CH/2);
      g.textAlign = 'center';
    }
    for (var r = 0; r < 9; r++) {
      for (var c = 0; c < 9; c++) {
        var x = X + c*CW, y = Y + r*CH, w = M[r][c];
        g.fillStyle = (r === row || c === row) ? '#fff3d6' : '#ffffff';
        g.fillRect(x, y, CW, CH);
        g.strokeStyle = '#cfd5df'; g.lineWidth = 1; g.strokeRect(x, y, CW, CH);
        g.fillStyle = w === INF ? '#9aa1ab' : '#1f2328';
        g.font = '12px sans-serif';
        g.fillText(w === INF ? '∞' : String(w), x + CW/2, y + CH/2 + 1);
      }
    }
    g.strokeStyle = '#2f3237'; g.lineWidth = 3;
    g.beginPath(); g.moveTo(X - 44, DIV); g.lineTo(X + 9*CW, DIV); g.stroke();

    g.textAlign = 'right'; g.fillStyle = '#6b7280'; g.font = '12px sans-serif';
    g.fillText('lowcost', X - 56, LY + CH/2);
    g.fillText('adjvex', X - 56, LY + CH + 26 + CH/2);
    g.textAlign = 'center';
    for (var k = 0; k < 9; k++) {
      var lx = X + k*CW;
      var changed = prev && prev.low[k] !== d.low[k];
      g.fillStyle = changed ? '#ffd8a8' : '#ffffff';
      g.fillRect(lx, LY, CW, CH);
      g.strokeStyle = '#cfd5df'; g.strokeRect(lx, LY, CW, CH);
      g.fillStyle = d.low[k] === 0 ? '#9aa1ab' : '#1f2328';
      g.font = '12px sans-serif';
      g.fillText(d.low[k] === INF ? '∞' : String(d.low[k]), lx + CW/2, LY + CH/2 + 1);

      var ay = LY + CH + 26;
      var ch2 = prev && prev.adj[k] !== d.adj[k];
      g.fillStyle = ch2 ? '#ffd8a8' : '#ffffff';
      g.fillRect(lx, ay, CW, CH);
      g.strokeStyle = '#cfd5df'; g.strokeRect(lx, ay, CW, CH);
      g.fillStyle = '#1f2328';
      g.fillText(V[d.adj[k]], lx + CW/2, ay + CH/2 + 1);
    }

    var msg = '初始：只有 A 在树中，lowcost 为 A 到各顶点的边权，adjvex 全是 A。';
    if (step > 0) {
      var name = ORDER[step-1];
      msg = '第 ' + step + ' 轮：并入 ' + name + '（lowcost 最小），用 ' + name + ' 的矩阵行更新 lowcost/adjvex。';
    }
    if (step === DATA.length - 1) msg = '9 个顶点全部并入，lowcost 全为 0，最小生成树完成，总权值 99。';
    g.textAlign = 'left'; g.fillStyle = '#5b6470'; g.font = '13px sans-serif';
    g.fillText(msg, 12, 576);

    readout.textContent = (step + 1) + ' / ' + DATA.length;
    prevBtn.style.opacity = step === 0 ? '0.45' : '1';
    nextBtn.style.opacity = step === DATA.length - 1 ? '0.45' : '1';
  }

  function go(n) {
    if (n < 0 || n > DATA.length - 1 || n === step) return;
    step = n; paint();
  }
  function stop() { if (timer) { clearInterval(timer); timer = null; } playBtn.innerHTML = '&#9654;'; }
  function play() {
    stop(); if (step >= DATA.length-1) go(0);
    playBtn.innerHTML = '&#10074;&#10074;';
    timer = setInterval(function () { if (step >= DATA.length-1) { stop(); return; } go(step+1); }, 1600);
  }
  prevBtn.addEventListener('click', function () { stop(); go(step-1); });
  nextBtn.addEventListener('click', function () { stop(); go(step+1); });
  playBtn.addEventListener('click', function () { if (timer) stop(); else play(); });

  paint();
})();
</script>
```

## 2）代码
邻接矩阵存带权无向图，`arc[i][j]` 存权值，不相连用 `INF` 表示。

```cpp
#include <stdio.h>

#define MAXSIZE 100
#define INF 32767          /* 表示两个顶点不直接相连 */

typedef char VertexType;
typedef int EdgeType;

typedef struct Matrix_Graph
{
	VertexType vertex[MAXSIZE];      /* 顶点表 */
	EdgeType arc[MAXSIZE][MAXSIZE];  /* 邻接矩阵，存边权 */
	int vertex_num;                  /* 顶点数 */
	int edge_num;                    /* 边数 */
} Matrix_Graph;

/* 建图：9 个顶点，15 条带权无向边 */
void CreateGraph(Matrix_Graph* G)
{
	G->vertex_num = 9;
	G->edge_num = 15;

	char alphabet[] = "ABCDEFGHI";
	for (int i = 0; alphabet[i] != '\0'; i++)
		G->vertex[i] = alphabet[i];

	/* 初始化：自己到自己为 0，其余先设为 INF（不连通） */
	for (int i = 0; i < G->vertex_num; i++)
		for (int j = 0; j < G->vertex_num; j++)
			G->arc[i][j] = (i == j) ? 0 : INF;

	/* 无向图，每条边填两次 */
	G->arc[0][1] = G->arc[1][0] = 10;  /* A-B */
	G->arc[0][5] = G->arc[5][0] = 11;  /* A-F */
	G->arc[1][2] = G->arc[2][1] = 18;  /* B-C */
	G->arc[1][6] = G->arc[6][1] = 16;  /* B-G */
	G->arc[1][8] = G->arc[8][1] = 12;  /* B-I */
	G->arc[2][3] = G->arc[3][2] = 22;  /* C-D */
	G->arc[2][8] = G->arc[8][2] = 8;   /* C-I */
	G->arc[3][4] = G->arc[4][3] = 20;  /* D-E */
	G->arc[3][6] = G->arc[6][3] = 24;  /* D-G */
	G->arc[6][7] = G->arc[7][6] = 19;  /* G-H */
	G->arc[3][7] = G->arc[7][3] = 16;  /* D-H */
	G->arc[3][8] = G->arc[8][3] = 21;  /* D-I */
	G->arc[4][5] = G->arc[5][4] = 26;  /* E-F */
	G->arc[4][7] = G->arc[7][4] = 7;   /* E-H */
	G->arc[5][6] = G->arc[6][5] = 17;  /* F-G */
}

/* Prim：从顶点 start 出发构造最小生成树 */
void Prim(Matrix_Graph* G, int start)
{
	int lowcost[MAXSIZE];  /* lowcost[j]：树内到树外顶点 j 的最小边权 */
	int adjvex[MAXSIZE];   /* adjvex[j]：这条最小边在树内的那个顶点 */
	int total = 0;         /* 最小生成树总权值 */

	/* 初始化：树中只有 start，候选边就是 start 的所有边 */
	for (int i = 0; i < G->vertex_num; i++)
	{
		lowcost[i] = G->arc[start][i];
		adjvex[i] = start;
	}
	lowcost[start] = 0;    /* 0 表示该顶点已经在树中 */

	/* 还要并入 n-1 个顶点，每次选一条最小边 */
	for (int i = 1; i < G->vertex_num; i++)
	{
		int min = INF;
		int k = -1;

		/* 在“树内 -> 树外”的边里找权值最小的一条 */
		for (int j = 0; j < G->vertex_num; j++)
		{
			if (lowcost[j] != 0 && lowcost[j] < min)
			{
				min = lowcost[j];
				k = j;
			}
		}

		if (k == -1)       /* 图不连通，提前结束 */
			break;

		printf("%c-%c:%d\n", G->vertex[adjvex[k]], G->vertex[k], min);
		total += min;
		lowcost[k] = 0;    /* 顶点 k 并入树 */

		/* 新顶点进来后，更新树外顶点的最小候选边 */
		for (int j = 0; j < G->vertex_num; j++)
		{
			if (lowcost[j] != 0 && G->arc[k][j] < lowcost[j])
			{
				lowcost[j] = G->arc[k][j];
				adjvex[j] = k;
			}
		}
	}

	printf("total = %d\n", total);
}

int main()
{
	Matrix_Graph G;
	CreateGraph(&G);
	Prim(&G, 0);          /* 从 A 开始 */

	return 0;
}
```
