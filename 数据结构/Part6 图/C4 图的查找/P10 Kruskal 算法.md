Joseph Bernard Kruskal

最小生成树（Kruskal 算法）

## 1）思路

把所有边按权值从小到大排序，依次取边：

- 若这条边的两个端点**不在同一个连通分量**里，就选它，并把两个分量合并；
- 若已经在同一分量，说明会成环，直接跳过。

选够 `n−1` 条边就得到最小生成树。判断连通分量用**并查集**。

## 2）动画

> 左边是图，右边是排好序的边表；红色为已选边，橙色为当前检查的边，灰色 ✕ 为成环跳过。

```viz
<div class="stage" style="height:360px;background:#fbfbfd;border:1px solid #e3e7ef">
  <canvas id="ks-canvas" width="900" height="620" style="display:block;width:100%;max-width:900px;margin:0 auto;height:auto"></canvas>
  <div style="position:absolute;left:0;right:0;bottom:8px;display:flex;align-items:center;justify-content:center;gap:10px">
    <button id="ks-prev" type="button" aria-label="上一步" style="width:34px;height:34px;border-radius:50%;border:0;background:#b9bec7;color:#fff;font-size:12px;line-height:1;cursor:pointer;padding:0">&#9198;</button>
    <button id="ks-play" type="button" aria-label="播放" style="width:34px;height:34px;border-radius:50%;border:0;background:#b9bec7;color:#fff;font-size:12px;line-height:1;cursor:pointer;padding:0">&#9654;</button>
    <button id="ks-next" type="button" aria-label="下一步" style="width:34px;height:34px;border-radius:50%;border:0;background:#b9bec7;color:#fff;font-size:12px;line-height:1;cursor:pointer;padding:0">&#9197;</button>
    <span id="ks-readout" style="font-size:12px;color:#7a828f;margin-left:2px">1 / 11</span>
  </div>
</div>
<script>
(function () {
  var cv = document.getElementById('ks-canvas');
  var g = cv.getContext('2d');
  var readout = document.getElementById('ks-readout');
  var prevBtn = document.getElementById('ks-prev');
  var playBtn = document.getElementById('ks-play');
  var nextBtn = document.getElementById('ks-next');

  var V = ['A','B','C','D','E','F','G','H','I'];
  var P = { A:[250,100], B:[140,160], C:[130,380], D:[380,400], E:[520,350], F:[450,120], G:[320,160], H:[440,260], I:[240,300] };
  var EDGES = [
    ['E','H',7],['C','I',8],['A','B',10],['A','F',11],['B','I',12],
    ['B','G',16],['D','H',16],['F','G',17],['B','C',18],['G','H',19],
    ['D','E',20],['D','I',21],['C','D',22],['D','G',24],['E','F',26]
  ];
  var C = { line:'#2f3237', red:'#e63946', orange:'#f08c00', skip:'#b0b6bf', text:'#1f2328', sub:'#6b7280' };
  var R = 19;

  /* 并查集：预先算出每条边是选还是跳过 */
  function buildFrames() {
    var parent = {};
    for (var i = 0; i < V.length; i++) parent[V[i]] = V[i];
    function find(x) { while (parent[x] !== x) { parent[x] = parent[parent[x]]; x = parent[x]; } return x; }
    var frames = [{ index:-1, pick:false, done:0 }];
    var picks = 0;
    for (var e = 0; e < EDGES.length && picks < 8; e++) {
      var a = find(EDGES[e][0]), b = find(EDGES[e][1]);
      var pick = a !== b;
      if (pick) { parent[a] = b; picks++; }
      frames.push({ index:e, pick:pick, done:picks });
    }
    return frames;
  }
  var FRAMES = buildFrames();

  var step = 0, timer = null;

  function edgeKey(a, b) { return a < b ? a+b : b+a; }

  function drawArrowless(x1, y1, x2, y2, color, width, dash) {
    g.save();
    g.strokeStyle = color; g.lineWidth = width;
    g.setLineDash(dash || []);
    g.beginPath(); g.moveTo(x1, y1); g.lineTo(x2, y2); g.stroke();
    g.restore();
  }

  function paint() {
    g.clearRect(0, 0, cv.width, cv.height);
    var fr = FRAMES[step];
    var picked = {}, skipped = {};
    for (var k = 1; k <= step; k++) {
      var f = FRAMES[k];
      var key = edgeKey(EDGES[f.index][0], EDGES[f.index][1]);
      if (f.pick) picked[key] = true; else skipped[key] = true;
    }
    var cur = step > 0 ? edgeKey(EDGES[fr.index][0], EDGES[fr.index][1]) : null;

    for (var i = 0; i < EDGES.length; i++) {
      var a = EDGES[i][0], b = EDGES[i][1], w = EDGES[i][2];
      var pa = P[a], pb = P[b], key = edgeKey(a,b);
      var x1 = pa[0], y1 = pa[1], x2 = pb[0], y2 = pb[1];
      var dx = x2-x1, dy = y2-y1, len = Math.sqrt(dx*dx+dy*dy) || 1;
      var ux = dx/len, uy = dy/len;
      x1 += ux*(R+2); y1 += uy*(R+2); x2 -= ux*(R+2); y2 -= uy*(R+2);
      var color = key === cur ? C.orange : (picked[key] ? C.red : (skipped[key] ? '#d7dbe1' : C.line));
      drawArrowless(x1, y1, x2, y2, color, (picked[key] || key === cur) ? 3 : 1.6, (picked[key] || key === cur) ? [] : [7,6]);
      var mx = (pa[0]+pb[0])/2, my = (pa[1]+pb[1])/2;
      g.font = 'bold 13px sans-serif'; g.textAlign = 'center'; g.textBaseline = 'middle';
      g.fillStyle = picked[key] ? C.red : (key === cur ? C.orange : C.text);
      g.fillText(String(w), mx + uy*11, my - ux*11);
      if (skipped[key]) {
        g.fillStyle = C.skip; g.font = 'bold 15px sans-serif';
        g.fillText('✕', mx, my);
      }
    }

    for (var n = 0; n < V.length; n++) {
      var name = V[n], p = P[name];
      g.beginPath(); g.arc(p[0], p[1], R, 0, Math.PI*2);
      g.fillStyle = '#ffffff'; g.fill();
      g.strokeStyle = '#3a3f47'; g.lineWidth = 1.6; g.stroke();
      g.fillStyle = C.text; g.font = 'bold 15px sans-serif';
      g.textAlign = 'center'; g.textBaseline = 'middle';
      g.fillText(name, p[0], p[1]+1);
    }

    /* 右侧排好序的边表 */
    var x0 = 640, y0 = 84, rh = 28;
    g.textAlign = 'left'; g.textBaseline = 'middle';
    g.fillStyle = C.text; g.font = 'bold 14px sans-serif';
    g.fillText('按权值排序的边', x0, 56);
    for (var r = 0; r < EDGES.length; r++) {
      var y = y0 + r*rh;
      var e = EDGES[r], kk = edgeKey(e[0], e[1]);
      var isCur = r === fr.index;
      var st = 'pending';
      for (var q = 1; q <= step; q++) {
        if (FRAMES[q].index === r) st = FRAMES[q].pick ? 'picked' : 'skip';
      }
      if (isCur && st === 'pending') st = step > 0 ? (fr.pick ? 'picked' : 'skip') : 'pending';
      g.fillStyle = isCur ? '#ffe8cc' : '#ffffff';
      g.fillRect(x0-8, y-13, 240, 26);
      g.strokeStyle = '#e1e5eb'; g.lineWidth = 1; g.strokeRect(x0-8, y-13, 240, 26);
      g.fillStyle = st === 'picked' ? C.red : (st === 'skip' ? C.skip : C.text);
      g.font = '13px sans-serif';
      g.fillText(String(e[2]), x0, y+1);
      g.fillText('(' + e[0] + ',' + e[1] + ')', x0+44, y+1);
      g.textAlign = 'right';
      g.fillText(st === 'picked' ? '选' : (st === 'skip' ? '✕' : ''), x0+220, y+1);
      g.textAlign = 'left';
    }

    var msg = '排序后从小到大依次检查每条边。';
    if (step > 0) {
      var ee = EDGES[fr.index];
      msg = fr.pick
        ? '检查 ' + ee[0] + '-' + ee[1] + '（' + ee[2] + '）：两端不在同一分量，选入最小生成树。'
        : '检查 ' + ee[0] + '-' + ee[1] + '（' + ee[2] + '）：两端已连通，选它会成环，跳过。';
    }
    if (fr.done >= 8) msg = '已选满 8 条边，最小生成树完成，总权值 7+8+10+11+12+16+16+19 = 99。';
    g.fillStyle = C.sub; g.font = '13px sans-serif'; g.textAlign = 'left';
    g.fillText(msg, 14, 30);

    readout.textContent = (step + 1) + ' / ' + FRAMES.length;
    prevBtn.style.opacity = step === 0 ? '0.45' : '1';
    nextBtn.style.opacity = step === FRAMES.length - 1 ? '0.45' : '1';
  }

  function go(n) {
    if (n < 0 || n > FRAMES.length - 1 || n === step) return;
    step = n; paint();
  }
  function stop() { if (timer) { clearInterval(timer); timer = null; } playBtn.innerHTML = '&#9654;'; }
  function play() {
    stop(); if (step >= FRAMES.length-1) go(0);
    playBtn.innerHTML = '&#10074;&#10074;';
    timer = setInterval(function () { if (step >= FRAMES.length-1) { stop(); return; } go(step+1); }, 1700);
  }
  prevBtn.addEventListener('click', function () { stop(); go(step-1); });
  nextBtn.addEventListener('click', function () { stop(); go(step+1); });
  playBtn.addEventListener('click', function () { if (timer) stop(); else play(); });

  paint();
})();
</script>
```

## 3）代码

```cpp
#include <stdio.h>
#include <stdlib.h>

typedef char VertexType;
typedef int EdgeType;

#define MAXSIZE 100
#define MAXEDGE 100
#define MAX 0x7fffffff

typedef struct Matrix_Graph
{
	VertexType vertex[MAXSIZE];          /* 顶点表 */
	EdgeType arc[MAXSIZE][MAXSIZE];      /* 邻接矩阵 */
	int vertex_num;                      /* 顶点数 */
	int edge_num;                        /* 边数 */
} Mat_Grph;

typedef struct Edge
{
	int begin;      /* 起点下标 */
	int end;        /* 终点下标 */
	int weight;     /* 权值 */
} Edge;

/* 初始化邻接矩阵：对角线 0，其余先置 MAX，再填 15 条边 */
void CreateGraph(Mat_Grph* G)
{
	G->vertex_num = 9;
	G->edge_num = 15;

	char alphabet[] = "ABCDEFGHI";
	for (char* p = alphabet; *p != '\0'; p++)
		G->vertex[*p - 'A'] = *p;

	for (int i = 0; i < G->vertex_num; i++)
	{
		for (int j = 0; j < G->vertex_num; j++)
		{
			if (i == j) G->arc[i][j] = 0;
			else G->arc[i][j] = MAX;
		}
	}

	/* A-B A-F */
	G->arc[0][1] = 10; G->arc[0][5] = 11;
	/* B-C B-G B-I */
	G->arc[1][2] = 18; G->arc[1][6] = 16;
	G->arc[1][8] = 12;
	/* C-D C-I */
	G->arc[2][3] = 22; G->arc[2][8] = 8;
	/* D-E D-G D-H D-I */
	G->arc[3][4] = 20; G->arc[3][6] = 24;
	G->arc[3][7] = 16; G->arc[3][8] = 21;
	/* E-F E-H */
	G->arc[4][5] = 26; G->arc[4][7] = 7;
	/* F-G */
	G->arc[5][6] = 17;
	/* G-H */
	G->arc[6][7] = 19;

	/* 无向图，矩阵对称 */
	for (int i = 0; i < G->vertex_num; i++)
		for (int j = 0; j < G->vertex_num; j++)
			G->arc[j][i] = G->arc[i][j];
}

/* 交换两条边 */
void Swap(Edge edges[], int i, int j)
{
	Edge temp = edges[i];
	edges[i] = edges[j];
	edges[j] = temp;
}

/* 按权值升序（选择排序） */
void SortEdges(Edge edges[], int edge_num)
{
	for (int i = 0; i < edge_num; i++)
		for (int j = i + 1; j < edge_num; j++)
			if (edges[i].weight > edges[j].weight)
				Swap(edges, i, j);
}

/* 并查集查根：parent[i] = -1 表示 i 是根 */
int Find(int* parent, int index)
{
	while (parent[index] >= 0)
		index = parent[index];

	return index;
}

void Kruskal(Mat_Grph G)
{
	Edge edges[MAXEDGE];
	int k = 0;

	/* 1. 从邻接矩阵中收集所有边 */
	for (int i = 0; i < G.vertex_num; i++)
	{
		for (int j = i + 1; j < G.vertex_num; j++)
			if (G.arc[i][j] < MAX)
			{
				edges[k].begin = i;
				edges[k].end = j;
				edges[k].weight = G.arc[i][j];
				k++;
			}
	}

	/* 2. 边按权值排序 */
	SortEdges(edges, k);

	/* 3. 并查集初始化：每个顶点单独成集 */
	int parent[MAXSIZE];
	for (int i = 0; i < G.vertex_num; i++)
		parent[i] = -1;

	/* 4. 依次选边，不成环就并入 */
	int total = 0;
	int count = 0;

	for (int i = 0; i < k; i++)
	{
		int n = Find(parent, edges[i].begin);
		int m = Find(parent, edges[i].end);

		if (n != m)                       /* 不在同一集合：可以选 */
		{
			parent[n] = m;                /* 合并 */
			printf("(%c, %c) %d\n",
			       G.vertex[edges[i].begin],
			       G.vertex[edges[i].end],
			       edges[i].weight);
			total += edges[i].weight;

			if (++count == G.vertex_num - 1)  /* 选够 n-1 条边 */
				break;
		}
	}

	printf("total = %d\n", total);
}

int main()
{
	Mat_Grph G;
	CreateGraph(&G);
	Kruskal(G);

	return 0;
}
```
