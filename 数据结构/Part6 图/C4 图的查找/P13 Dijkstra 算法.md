Edsger Wybe Dijkstra (艾兹赫尔 · 韦伯 · 戴克斯特拉，1972年图灵奖获得者)

## 1）算法概述 --- “逐层扩展、步步为营”
(**单源最短路径**)
1）从起点出发，初始化到各个顶点的距离（起点为 0，其他为无穷大）
2）每次从 “未访问的顶点” 中，找出 “当前距离起点最近的那个”
3）以这个顶点为中转，尝试 “放松” 它所有相邻顶点的距离
4）重复第2、3步，直到所有顶点都被 “确定” 最短路径为止


>\[注]：
>初学者总是会走入一个误区：以为算法是用来计算从起点到终点的最短路径的。
>
>算法不是以终点为导向的，而是以起点为核心、全图向外扩展的策略。
>
>也就是说：通过算法可以直接获取从起点到全图任意以后一个点的最短路径。当指定一个终点时，算法会直接告诉你从起点到终点的最短路径。
>
>它的目标从来不是：“我从 A 出发怎么尽快到达 B ？”，
>而是：”我怎么从 A 出发，把所有点的最短路径都确定清楚？“

## 2）动画
```viz
<div style="margin:6px 0 14px">
  <canvas id="dj-canvas" width="1000" height="765" style="display:block;width:100%;max-width:1000px;height:auto"></canvas>
  <div style="display:flex;align-items:center;justify-content:center;gap:12px;margin-top:10px">
    <button id="dj-prev" type="button" aria-label="上一帧" style="display:inline-flex;align-items:center;justify-content:center;width:34px;height:34px;border-radius:50%;border:0;background:#b9bec7;color:#fff;font-size:12px;line-height:1;cursor:pointer;padding:0">&#9198;</button>
    <button id="dj-play" type="button" aria-label="播放" style="display:inline-flex;align-items:center;justify-content:center;width:38px;height:38px;border-radius:50%;border:0;background:#b9bec7;color:#fff;font-size:11px;line-height:1;cursor:pointer;padding:0">&#9654;</button>
    <button id="dj-next" type="button" aria-label="下一帧" style="display:inline-flex;align-items:center;justify-content:center;width:34px;height:34px;border-radius:50%;border:0;background:#b9bec7;color:#fff;font-size:12px;line-height:1;cursor:pointer;padding:0">&#9197;</button>
    <span id="dj-readout" style="font:13px/1 sans-serif;color:#6b7280;display:inline-flex;align-items:center;height:34px">0 / 17</span>
  </div>
</div>
<script>
(function () {
  var cv = document.getElementById('dj-canvas');
  if (!cv) return;
  var g = cv.getContext('2d');
  var W = 1000, H = 765;
  var N = [[222,235],[361,155],[361,315],[500,75],[500,235],[500,395],[639,155],[639,315],[778,235]];
  var R = 26;
  var EDGES = [[0,1,1],[0,2,5],[1,2,3],[1,3,7],[1,4,5],[2,4,1],[2,5,7],[3,4,2],[3,6,3],[4,5,3],[4,6,6],[4,7,9],[5,7,5],[6,7,2],[6,8,7],[7,8,4]];
  var adj = []; for (var i=0;i<9;i++) adj.push([]);
  for (var e=0;e<EDGES.length;e++) { var u=EDGES[e][0], v=EDGES[e][1], w=EDGES[e][2]; adj[u].push([v,w]); adj[v].push([u,w]); }

  var dist = [], path = [], done = [], order = [];
  for (i=0;i<9;i++){ dist.push(Infinity); path.push(-1); done.push(false); }
  dist[0] = 0;
  var HIST=[];
  HIST.push({d:dist.slice(),p:path.slice()});
  for (var k=0;k<9;k++) {
    var u = -1;
    for (i=0;i<9;i++) if (!done[i] && dist[i] < Infinity && (u<0 || dist[i] < dist[u])) u = i;
    if (u < 0) break;
    done[u] = true; order.push(u);
    for (var q=0;q<adj[u].length;q++) {
      var v2 = adj[u][q][0], w2 = adj[u][q][1];
      if (!done[v2] && dist[u] + w2 < dist[v2]) { dist[v2] = dist[u] + w2; path[v2] = u; }
    }
    HIST.push({d:dist.slice(),p:path.slice()});
  }

  var BASE=[63,67,72], CAND=[242,183,5], TREE=[232,89,12], WHITE=[255,255,255], ORA=[240,138,36], TXT=[31,35,40];

  var MAXSTEP=17;
  function stateOf(s) {
    var summary = s >= 10;
    var k = summary ? (s - 9) : s;
    var dn=[]; for (var i=0;i<9;i++) dn.push(false);
    if (summary) { for (i=0;i<9;i++) dn[i]=true; }
    else { for (i=0;i<k;i++) dn[order[i]]=true; }
    var hh=HIST[Math.min(k,HIST.length-1)], hd=hh.d, hp=hh.p;
    var node=[], edge=[];
    for (i=0;i<9;i++) node.push(dn[i]?ORA:WHITE);
    var idx=[]; for (i=0;i<9;i++) idx[i]=order.indexOf(i);

    var notes=[], pathSet={}, pathEdge={};
    if (summary) {
      for (var m=1;m<=k;m++) {
        var cur=order[m], arr=[];
        while(cur!==0 && cur>=0){ arr.unshift('V'+cur); cur=hp[cur]; if(cur<0) break; }
        arr.unshift('V0');
        notes.push('V0 → V'+order[m]+' = '+hd[order[m]]+'   路径：'+arr.join(' → '));
      }
      var tt=order[k];
      while(tt>=0){ pathSet[tt]=true; if(tt===0) break; var pv=hp[tt]; if(pv<0) break; pathEdge[Math.min(tt,pv)*10+Math.max(tt,pv)]=true; tt=pv; }
    }

    for (i=0;i<EDGES.length;i++) {
      var a=EDGES[i][0], b=EDGES[i][1];
      var isTree = (hp[b]===a && b!==0) || (hp[a]===b && a!==0);
      if (summary && isTree && pathEdge[Math.min(a,b)*10+Math.max(a,b)]) edge.push(TREE);
      else if (!summary && dn[a]!==dn[b]) edge.push(CAND);
      else edge.push(BASE);
    }
    var vals=[];
    for (i=0;i<9;i++){ var known=hd[i]<Infinity; vals.push({p: i===0?'0':(known&&hp[i]>=0?'V'+hp[i]:''), d: known?String(hd[i]):''}); }
    var target = summary && k>0 ? order[k] : (s>0 && s<=9 ? order[s-1] : -1);
    var hl=[]; for (i=0;i<9;i++) hl.push(summary ? !!pathSet[i] : i<k);
    return {done:dn,node:node,edge:edge,vals:vals,target:target,notes:notes,hl:hl};
  }
  var STATES=[]; for (var s=0;s<=MAXSTEP;s++) STATES.push(stateOf(s));

  function mix(a,b,t){ return [a[0]+(b[0]-a[0])*t, a[1]+(b[1]-a[1])*t, a[2]+(b[2]-a[2])*t]; }
  function rgb(c){ return 'rgb('+Math.round(c[0])+','+Math.round(c[1])+','+Math.round(c[2])+')'; }
  function line(x1,y1,x2,y2,c,w,dash){ g.save(); g.strokeStyle=rgb(c); g.lineWidth=w; if(dash) g.setLineDash(dash); g.beginPath(); g.moveTo(x1,y1); g.lineTo(x2,y2); g.stroke(); g.restore(); }
  function circle(x,y,r,fill,stroke,sw){ g.beginPath(); g.arc(x,y,r,0,Math.PI*2); g.fillStyle=rgb(fill); g.fill(); g.strokeStyle=rgb(stroke); g.lineWidth=sw; g.stroke(); }

  function paint(a,b,t) {
    g.clearRect(0,0,W,H);
    g.fillStyle='#fbfbfd'; g.fillRect(0,0,W,H);
    g.font='600 16px sans-serif'; g.fillStyle='#1f2328'; g.textAlign='left'; g.textBaseline='alphabetic';
    g.fillText('Dijkstra 单源最短路：从 V0 出发，每次确定当前距离最小的顶点',20,32);
    for (var i=0;i<EDGES.length;i++) {
      var a1=N[EDGES[i][0]], b1=N[EDGES[i][1]];
      var col=mix(a.edge[i],b.edge[i],t);
      var isCand = b.edge[i]===CAND, isTree = b.edge[i]===TREE;
      line(a1[0],a1[1],b1[0],b1[1],col,isTree?4.2:1.8,isCand?[6,5]:null);
    }
    g.font='13px sans-serif'; g.textAlign='center'; g.textBaseline='middle';
    for (i=0;i<EDGES.length;i++) {
      var p=N[EDGES[i][0]], q1=N[EDGES[i][1]];
      var mx=(p[0]+q1[0])/2, my=(p[1]+q1[1])/2;
      var dx=q1[0]-p[0], dy=q1[1]-p[1], L=Math.hypot(dx,dy)||1;
      var ox=-dy/L*11, oy=dx/L*11;
      g.fillStyle='#1f2328'; g.fillText(String(EDGES[i][2]), mx+ox, my+oy);
    }
    for (i=0;i<9;i++) {
      var fill=mix(a.node[i],b.node[i],t);
      circle(N[i][0],N[i][1],R,fill,[31,35,40],1.6);
      g.fillStyle='#1f2328'; g.font='600 15px sans-serif'; g.textAlign='center'; g.textBaseline='middle';
      g.fillText('V'+i,N[i][0],N[i][1]);
    }
    if (b.target>=0) {
      g.beginPath(); g.arc(N[b.target][0],N[b.target][1],R+5,0,Math.PI*2);
      g.strokeStyle='#e8590c'; g.lineWidth=3; g.stroke();
    }

    var x0=73, y0=445, cw=95, hh=42;
    g.fillStyle='#ffffff'; g.fillRect(x0,y0,cw*9,hh*3);
    for (i=0;i<9;i++) if (b.hl[i]) {
      g.fillStyle='#f4b183'; g.fillRect(x0+i*cw, y0, cw, hh);
    }
    g.strokeStyle='#22262b'; g.lineWidth=1.2;
    g.strokeRect(x0,y0,cw*9,hh*3);
    for (i=1;i<9;i++){ g.beginPath(); g.moveTo(x0+i*cw,y0); g.lineTo(x0+i*cw,y0+hh*3); g.stroke(); }
    g.beginPath(); g.moveTo(x0,y0+hh); g.lineTo(x0+cw*9,y0+hh); g.stroke();
    g.beginPath(); g.moveTo(x0,y0+hh*2); g.lineTo(x0+cw*9,y0+hh*2); g.stroke();
    g.fillStyle='#1f2328'; g.font='14px sans-serif'; g.textAlign='right'; g.textBaseline='middle';
    g.fillText('path',x0-10,y0+hh*1.5);
    g.fillText('distance',x0-10,y0+hh*2.5);
    g.textAlign='center';
    for (i=0;i<9;i++) g.fillText('V'+i, x0+cw*i+cw/2, y0+hh/2);

    for (i=0;i<9;i++) {
      var va=a.vals[i];
      var cxa=x0+cw*i+cw/2;
      g.textAlign='center';
      if (va.p!=='') { g.globalAlpha=1-t; g.fillStyle='#1f2328'; g.font='14px sans-serif'; g.fillText(va.p,cxa,y0+hh*1.5); }
      if (va.d!=='') { g.globalAlpha=1-t; g.fillStyle='#1f2328'; g.font='14px sans-serif'; g.fillText(va.d,cxa,y0+hh*2.5); }
      g.globalAlpha=1;
    }
    for (i=0;i<9;i++) {
      var vb=b.vals[i];
      var cxb=x0+cw*i+cw/2;
      g.textAlign='center';
      if (vb.p!=='') { g.globalAlpha=t; g.fillStyle='#1f2328'; g.font='14px sans-serif'; g.fillText(vb.p,cxb,y0+hh*1.5); }
      if (vb.d!=='') { g.globalAlpha=t; g.fillStyle='#1f2328'; g.font='14px sans-serif'; g.fillText(vb.d,cxb,y0+hh*2.5); }
      g.globalAlpha=1;
    }
    if (b.notes && b.notes.length) {
      g.font='600 13px sans-serif'; g.fillStyle='#e8590c'; g.textAlign='left'; g.textBaseline='alphabetic';
      for (var ni=0;ni<b.notes.length;ni++) g.fillText(b.notes[ni],14,595+ni*18);
    }
  }

  var step=0, cur=STATES[0], prev=STATES[0], t0=0, raf=null;
  var prevBtn=document.getElementById('dj-prev'), nextBtn=document.getElementById('dj-next'), playBtn=document.getElementById('dj-play'), readout=document.getElementById('dj-readout');
  var timer=null;

  function setStep(n){
    if (n<0 || n>MAXSTEP || n===step) return;
    step=n; prev=cur; cur=STATES[n]; t0=(typeof performance!=='undefined'?performance.now():Date.now());
    if (raf) cancelAnimationFrame(raf);
    raf=requestAnimationFrame(tick);
    readout.textContent = step+' / '+MAXSTEP;
    prevBtn.style.opacity = step===0?'0.45':'1';
    nextBtn.style.opacity = step===MAXSTEP?'0.45':'1';
  }
  function tick(){
    var el=(typeof performance!=='undefined'?performance.now():Date.now())-t0;
    var k=Math.min(1,el/450);
    paint(prev,cur,k);
    if (k<1) raf=requestAnimationFrame(tick); else prev=cur;
  }
  prevBtn.addEventListener('click',function(){ stop(); setStep(step-1); });
  nextBtn.addEventListener('click',function(){ stop(); setStep(step+1); });
  function stop(){ if(timer){ clearInterval(timer); timer=null; } playBtn.innerHTML='&#9654;'; }
  function play(){
    stop();
    if (step>=MAXSTEP) setStep(0);
    playBtn.innerHTML='&#10074;&#10074;';
    timer=setInterval(function(){ if(step>=MAXSTEP){stop();return;} setStep(step+1); }, 1800);
  }
  playBtn.addEventListener('click',function(){ if(timer) stop(); else play(); });

  paint(STATES[0],STATES[0],1);
})();
</script>
```

## 3）代码
```cpp
#include <stdio.h>

#define MAXSIZE 100
#define INF 32767          /* 表示两个顶点不直接相连 */

typedef char VertexType;
typedef int EdgeType;

typedef struct Matrix_Graph
{
	VertexType vertex[MAXSIZE];      /* 顶点 */
	EdgeType arc[MAXSIZE][MAXSIZE];  /* 邻接矩阵，存放权值 */
	int vertex_num;                  /* 顶点数 */
	int edge_num;                    /* 边数 */
} Matrix_Graph;

/* 建图：9 个顶点 V0~V8，16 条带权无向边（与动画一致） */
void CreateGraph(Matrix_Graph* G)
{
	G->vertex_num = 9;
	G->edge_num = 16;

	for (int i = 0; i < G->vertex_num; i++)
		G->vertex[i] = '0' + i;      /* 顶点名 V0 ~ V8 */

	/* 初始化：邻接矩阵先全部置为 INF（不直接相连） */
	for (int i = 0; i < G->vertex_num; i++)
		for (int j = 0; j < G->vertex_num; j++)
			G->arc[i][j] = INF;

	/* 对角线：自己到自己距离为 0 */
	for (int i = 0; i < G->vertex_num; i++)
		G->arc[i][i] = 0;

	/* 无向图，每条边存两次 */
	G->arc[0][1] = G->arc[1][0] = 1;   /* V0-V1 */
	G->arc[0][2] = G->arc[2][0] = 5;   /* V0-V2 */
	G->arc[1][2] = G->arc[2][1] = 3;   /* V1-V2 */
	G->arc[1][3] = G->arc[3][1] = 7;   /* V1-V3 */
	G->arc[1][4] = G->arc[4][1] = 5;   /* V1-V4 */
	G->arc[2][4] = G->arc[4][2] = 1;   /* V2-V4 */
	G->arc[2][5] = G->arc[5][2] = 7;   /* V2-V5 */
	G->arc[3][4] = G->arc[4][3] = 2;   /* V3-V4 */
	G->arc[3][6] = G->arc[6][3] = 3;   /* V3-V6 */
	G->arc[4][5] = G->arc[5][4] = 3;   /* V4-V5 */
	G->arc[4][6] = G->arc[6][4] = 6;   /* V4-V6 */
	G->arc[4][7] = G->arc[7][4] = 9;   /* V4-V7 */
	G->arc[5][7] = G->arc[7][5] = 5;   /* V5-V7 */
	G->arc[6][7] = G->arc[7][6] = 2;   /* V6-V7 */
	G->arc[6][8] = G->arc[8][6] = 7;   /* V6-V8 */
	G->arc[7][8] = G->arc[8][7] = 4;   /* V7-V8 */
}

void PrintResult(Matrix_Graph* G, int distance[], int path[], int begin);

/* 在未确定最短路径的顶点中，选出 distance 最小的顶点下标 */
int choose(Matrix_Graph* G, int distance[], int found[])
{
	int min = INF;
	int k = -1;

	for (int j = 0; j < G->vertex_num; j++)
	{
		if (!found[j] && distance[j] < min)
		{
			min = distance[j];
			k = j;
		}
	}

	return k;   /* 找不到返回 -1（图不连通） */
}

/* Dijkstra：求起点 begin 到其余各顶点的最短距离和路径 */
void Dijkstra(Matrix_Graph* G, int begin)
{
	int distance[MAXSIZE];  /* distance[j]：起点到 j 的当前最短距离 */
	int path[MAXSIZE];   /* path[j]：j 在最短路径上的前驱 */
	int found[MAXSIZE];  /* found[j]：j 是否已确定最短距离 */

	/* 初始化：只把 begin 的直接邻居写进 distance */
	for (int i = 0; i < G->vertex_num; i++)
	{
		distance[i] = G->arc[begin][i];
		path[i] = (i == begin) ? -1 : begin;
		found[i] = 0;
	}
	distance[begin] = 0;
	found[begin] = 1;

	/* 还要确定 n-1 个顶点，每次用 choose 选出最小的 */
	for (int i = 1; i < G->vertex_num; i++)
	{
		int k = choose(G, distance, found);
		if (k == -1)       /* 剩下的顶点都不可达 */
			break;

		found[k] = 1;
		printf("V0 -> V%c = %d\n", G->vertex[k], distance[k]);

		/* 用 k 作为中转，尝试更新其它未确定顶点的距离 */
		for (int j = 0; j < G->vertex_num; j++)
		{
			if (!found[j] && G->arc[k][j] != INF &&
			    distance[k] + G->arc[k][j] < distance[j])
			{
				distance[j] = distance[k] + G->arc[k][j];
				path[j] = k;
			}
		}
	}

	PrintResult(G, distance, path, begin);
}


/* 单独打印：每个顶点的最短距离和完整路径 */
void PrintResult(Matrix_Graph* G, int distance[], int path[], int begin)
{
	printf("\n最短路径：\n");

	for (int i = 0; i < G->vertex_num; i++)
	{
		printf("V%c -> V%c = %d，路径：", G->vertex[begin], G->vertex[i], distance[i]);

		int route[MAXSIZE];
		int top = 0;
		int cur = i;
		while (cur != -1 && top < MAXSIZE)
		{
			route[top++] = cur;
			cur = path[cur];
		}

		for (int t = top - 1; t >= 0; t--)
		{
			printf("V%c", G->vertex[route[t]]);
			if (t > 0)
				printf(" -> ");
		}
		printf("\n");
	}
}

int main()
{
	Matrix_Graph G;
	CreateGraph(&G);
	Dijkstra(&G, 0);      /* 从 V0 出发 */

	return 0;
}
```