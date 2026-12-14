在交通路径规划中，不仅关心从出发地到目的地的最短路线，还希望可以一口气获得所有城市两两之间的最短路径信息，以便可以快速查找和调度。
这时候，Floyd算法就登场了。

Floyd算法的核心思路是：尝试让每一个顶点去作为 “中转点”，看看能不能让两个点之间的路径变得更短 (**全源最短路径**)
假设图中有 n 个顶点，那么就依次尝试用顶点 0，1，...，n-1 作为 “中转站” 去更新任意两个顶点之间的路径长度。

## 1）分析
在 Dijkstra算法 中：
用 `int distance[MAXSIZE];` 来保存相邻两个顶点之间的距离 (权值)
用 `int path[MAXSIZE];` 来保存从起点出发到当前顶点的最短路径长度

在 Floyd算法 中：将这两个一维数组改成二维数组，功能不变：

```viz
<div style="margin:6px 0 14px">
  <canvas id="fd-canvas" width="900" height="420" style="display:block;width:100%;max-width:860px;height:auto"></canvas>
  <div style="display:flex;align-items:center;justify-content:center;gap:12px;margin-top:10px">
    <button id="fd-prev" type="button" style="display:inline-flex;align-items:center;justify-content:center;width:34px;height:34px;border-radius:50%;border:0;background:#b9bec7;color:#fff;font-size:12px;cursor:pointer;padding:0">&#9198;</button>
    <button id="fd-play" type="button" style="display:inline-flex;align-items:center;justify-content:center;width:38px;height:38px;border-radius:50%;border:0;background:#b9bec7;color:#fff;font-size:11px;cursor:pointer;padding:0">&#9654;</button>
    <button id="fd-next" type="button" style="display:inline-flex;align-items:center;justify-content:center;width:34px;height:34px;border-radius:50%;border:0;background:#b9bec7;color:#fff;font-size:12px;cursor:pointer;padding:0">&#9197;</button>
    <span id="fd-readout" style="font:600 13px sans-serif;color:#555;min-width:52px;text-align:center">1 / 2</span>
  </div>
</div>
<script>
(function () {
  var cv = document.getElementById('fd-canvas');
  if (!cv) return;
  var g = cv.getContext('2d');
  var W = 900, H = 420;
  var C = { line:'#2f3237', text:'#1f2328', sub:'#6b7280', orange:'#e8590c', red:'#c92a2a', blue:'#2f6fd0', cell:'#e8590c' };

  var G = { V0:[170,50], V1:[75,215], V2:[265,215] };
  var EDGES = [['V0','V1',2],['V0','V2',1],['V1','V2',5]];
  var D0 = [[0,2,1],[2,0,3],[1,3,0]];

  function line(x1,y1,x2,y2,color,w,dash){ g.save(); g.beginPath(); g.setLineDash(dash||[]); g.strokeStyle=color; g.lineWidth=w; g.moveTo(x1,y1); g.lineTo(x2,y2); g.stroke(); g.restore(); }
  function circle(x,y,r,fill,stroke,w){ g.beginPath(); g.arc(x,y,r,0,Math.PI*2); if(fill){g.fillStyle=fill;g.fill();} if(stroke){g.strokeStyle=stroke;g.lineWidth=w||1.6;g.stroke();} }

  function graph(showD0){
    for (var e=0;e<EDGES.length;e++){
      var a=G[EDGES[e][0]], b=G[EDGES[e][1]];
      line(a[0],a[1],b[0],b[1],C.line,1.8);
      var mx=(a[0]+b[0])/2, my=(a[1]+b[1])/2;
      if (EDGES[e][0]==='V1' && EDGES[e][1]==='V2'){ mx+=0; my+=22; }
      else if (EDGES[e][1]==='V1'){ mx-=16; my-=6; }
      else { mx+=16; my-=6; }
      g.fillStyle='#fff'; g.fillRect(mx-12,my-12,24,24);
      g.fillStyle=C.text; g.font='600 15px sans-serif'; g.textAlign='center'; g.textBaseline='middle';
      g.fillText(String(EDGES[e][2]), mx, my);
    }
    for (var k in G){ var p=G[k]; circle(p[0],p[1],30,'#fff',C.line,1.8); g.fillStyle=C.text; g.font='700 17px sans-serif'; g.textAlign='center'; g.textBaseline='middle'; g.fillText(k, p[0], p[1]); }
    if (showD0){
      g.fillStyle=C.orange; g.font='600 13px sans-serif'; g.textAlign='center';
      g.fillText('v1 → v2：5 > 2 + 1 = 3', 245, 295);
    }
  }

  function matrix(x0,y0,title,data,hi){
    var cw=42, lw=40, rh=34;
    g.textAlign='center'; g.textBaseline='middle';
    g.fillStyle=C.text; g.font='700 17px sans-serif'; g.fillText(title, x0+lw+1.5*cw, y0-14);
    // 列标题 V0 V1 V2
    g.fillStyle=C.orange; g.font='600 14px sans-serif';
    for (var j=0;j<3;j++) g.fillText('V'+j, x0+lw+cw*j+cw/2, y0);
    for (var i=0;i<3;i++){
      // 行标题
      g.fillStyle=C.red; g.fillText('V'+i, x0+lw/2, y0+rh*(i+1)+rh/2);
      for (var j2=0;j2<3;j2++){
        var cx=x0+lw+cw*j2, cy=y0+rh*(i+1);
        if (hi && hi[i] && hi[i][j2]){
          g.fillStyle='#fff1e6'; g.fillRect(cx+1,cy+1,cw-2,rh-2);
        }
        g.fillStyle=C.text; g.font=(hi&&hi[i]&&hi[i][j2])?'700 16px sans-serif':'600 15px sans-serif';
        g.fillText(String(data[i][j2]), cx+cw/2, cy+rh/2);
      }
    }
    // 竖线
    line(x0+lw, y0+6, x0+lw, y0+rh*4, C.line, 1.4);
  }

  function paint(step, alpha){
    g.clearRect(0,0,W,H);
    graph(step>=1);
    matrix(430, 40, 'D⁻¹', [[0,2,1],[2,0,5],[1,5,0]], null);
    matrix(430, 255, 'P⁻¹', [[0,1,2],[0,1,2],[0,1,2]], null);
    if (step>=1){
      g.save(); g.globalAlpha=alpha;
      var hi=[[0,0,0],[0,0,1],[0,1,0]];
      matrix(720, 40, 'D⁰', D0, hi);
      matrix(720, 255, 'P⁰', [[0,1,2],[0,1,0],[0,0,2]], hi);

      // D⁻¹ → D⁰ 的箭头
      var ax1=602, ax2=712, ay=107;
      line(ax1, ay, ax2-8, ay, C.sub, 2.2);
      g.beginPath();
      g.moveTo(ax2, ay); g.lineTo(ax2-10, ay-5); g.lineTo(ax2-10, ay+5); g.closePath();
      g.fillStyle=C.sub; g.fill();

      g.fillStyle=C.sub; g.font='600 12px sans-serif'; g.textAlign='center'; g.textBaseline='alphabetic';
      g.fillText('以 V0 中转', (ax1+ax2)/2, ay-10);

      // P⁻¹ → P⁰ 的箭头
      var py=322;
      line(ax1, py, ax2-8, py, C.sub, 2.2);
      g.beginPath();
      g.moveTo(ax2, py); g.lineTo(ax2-10, py-5); g.lineTo(ax2-10, py+5); g.closePath();
      g.fillStyle=C.sub; g.fill();
      g.fillText('记录中转点', (ax1+ax2)/2, py-10);
      g.restore();
    }
  }

  var step=0, MAX=1, raf=null, timer=null;
  var prev=document.getElementById('fd-prev'), next=document.getElementById('fd-next'),
      play=document.getElementById('fd-play'), out=document.getElementById('fd-readout');

  function setStep(s, animate){
    s=Math.max(0,Math.min(MAX,s));
    var from=step; step=s; out.textContent=(s+1)+' / 2';
    if (raf){ cancelAnimationFrame(raf); raf=null; }
    if (animate && from!==s){
      var t0=performance.now();
      var tick=function(t){
        var p=Math.min(1,(t-t0)/320); var a=s===1?p:1-p;
        paint(s,a);
        if (p<1) raf=requestAnimationFrame(tick); else raf=null;
      };
      raf=requestAnimationFrame(tick);
    } else paint(s,1);
  }
  prev.addEventListener('click',function(){ stop(); setStep(step-1,true); });
  next.addEventListener('click',function(){ stop(); setStep(step+1,true); });
  function stop(){ if(timer){clearInterval(timer);timer=null;} play.innerHTML='&#9654;'; }
  function start(){ stop(); if(step>=MAX) setStep(0,false); play.innerHTML='&#10074;&#10074;'; timer=setInterval(function(){ if(step>=MAX){stop();return;} setStep(step+1,true); },1800); }
  play.addEventListener('click',function(){ timer?stop():start(); });
  window.addEventListener('resize',function(){ paint(step,1); });
  paint(0,1);
})();
</script>
```

(约定D矩阵中：列为起点顶点，行为终点顶点，值为距离或权重)
如图所示：v1 -> v2 是 5；但是经过 v0，即: v1 -> v0 -> v2 为：2 + 1 = 3
那么要求最短路径，v0就可以当作 “中转点”：$D^{-1}[1][2] > D^{-1}[1][0] + D^{-1}[0][2]$

然后更新 D矩阵：$D^0[1][2] = D^0[1][0] + D^0[0][2]$
代码实现表示为：$D^0[j][k] = D^{-1}[j][i] + D^{-1}[i][k]$，其中：i 为 “中转点”

(约定P矩阵中：列为起点位置，行为终点位置，值为终点位置)
如图所示：v0 -> v1 的终点为：v1，故：$P^{-1}[0][1] = 1$
转换后：v1不能直接到v2：v1 -> v2 的值为 0，即：$P^0[1][2] = 0$，v0作为  “中转点”

>本质 Floyd算法：path二维数组存储的是后继节点的下标索引；
>而在 Dijkstra算法：path一维数组存储的是前驱节点的下标索引。

## 2）动画

```viz height=820
<div class="fa-stage" style="position:relative;padding:10px 12px;border:1px solid #e3e7ef;border-radius:10px;background:#fbfbfd">
  <canvas id="fa-canvas" width="920" height="760" style="display:block;width:100%;max-width:860px;height:auto"></canvas>
  <div style="position:absolute;left:10px;right:10px;bottom:6px;display:flex;align-items:center;justify-content:center;gap:8px;font:12px/1.2 sans-serif;color:#6b7280">
    <button id="fa-prev" type="button" style="display:inline-flex;align-items:center;justify-content:center;width:34px;height:34px;border-radius:50%;border:0;background:#b9bec7;color:#fff;font-size:12px;cursor:pointer;padding:0">&#9198;</button>
    <button id="fa-play" type="button" style="display:inline-flex;align-items:center;justify-content:center;width:38px;height:38px;border-radius:50%;border:0;background:#b9bec7;color:#fff;font-size:11px;cursor:pointer;padding:0">&#9654;</button>
    <span style="color:#9aa1ac"><span id="fa-readout">1 / 10</span></span>
    <button id="fa-next" type="button" style="display:inline-flex;align-items:center;justify-content:center;width:34px;height:34px;border-radius:50%;border:0;background:#b9bec7;color:#fff;font-size:12px;cursor:pointer;padding:0">&#9197;</button>
  </div>
</div>
<script>
(function(){
  var canvas = document.getElementById('fa-canvas');
  if (!canvas) return;
  var ctx = canvas.getContext('2d');
  var W = 920, H = 760;
  var C = { bg:'#fbfbfd', line:'#2f3237', text:'#1f2328', sub:'#6b7280', node:'#ffffff',
            head:'#f2b705', hl:'#fff1d6', hlLine:'#f0a020' };

  var N = 9;
  var EDGES = [[0,1,1],[0,2,5],[1,2,3],[1,3,7],[1,4,5],[2,4,1],[2,5,7],
               [3,4,2],[3,6,3],[4,5,3],[4,6,6],[4,7,9],[5,7,5],[6,7,2],[6,8,7],[7,8,4]];
  var INF = 9999;
  var POS = [[200,160],[321,90],[321,230],[442,20],[442,160],[442,300],[563,90],[563,230],[684,160]];

  function copy(m){ return m.map(function(r){ return r.slice(); }); }

  /* 计算 Floyd 的每一轮快照 */
  var snaps = [];
  var dist = [], path = [];
  for (var i=0;i<N;i++){
    dist[i]=[]; path[i]=[];
    for (var j=0;j<N;j++){ dist[i][j]=(i===j?0:INF); path[i][j]=j; }
  }
  for (var e=0;e<EDGES.length;e++){
    var u=EDGES[e][0], v=EDGES[e][1], w=EDGES[e][2];
    dist[u][v]=w; dist[v][u]=w;
  }
  snaps.push({d:copy(dist), p:copy(path), up:[]});
  for (var k=0;k<N;k++){
    var up=[];
    for (var a=0;a<N;a++) for (var b=0;b<N;b++){
      if (dist[a][k] + dist[k][b] < dist[a][b]){
        dist[a][b] = dist[a][k] + dist[k][b];
        path[a][b] = k;
        up.push([a,b]);
      }
    }
    snaps.push({d:copy(dist), p:copy(path), up:up});
  }

  function circle(x,y,r){ ctx.beginPath(); ctx.arc(x,y,r,0,Math.PI*2); }

  function line(a,b,color,w){
    ctx.strokeStyle=color; ctx.lineWidth=w;
    ctx.beginPath(); ctx.moveTo(a[0],a[1]); ctx.lineTo(b[0],b[1]); ctx.stroke();
  }

  function drawGraph(step){
    var R=19;
    var k = step>0 ? step-1 : -1;
    var hi = {};
    if (k >= 0 && snaps[step]){
      snaps[step].up.forEach(function(pr){
        [[pr[0],k],[k,pr[1]]].forEach(function(e){
          if (e[0] !== e[1]) hi[Math.min(e[0],e[1])+'-'+Math.max(e[0],e[1])] = 1;
        });
      });
    }
    for (var e=0;e<EDGES.length;e++){
      var u=EDGES[e][0], v=EDGES[e][1];
      var key = Math.min(u,v)+'-'+Math.max(u,v);
      var a=POS[u], b=POS[v];
      var dx=b[0]-a[0], dy=b[1]-a[1], len=Math.hypot(dx,dy)||1;
      var hot = !!hi[key];
      line([a[0]+dx/len*(R-1),a[1]+dy/len*(R-1)],[b[0]-dx/len*(R-1),b[1]-dy/len*(R-1)], hot ? C.head : C.line, hot ? 3.2 : 1.8);
    }
    ctx.font='13px sans-serif'; ctx.textAlign='center'; ctx.textBaseline='middle';
    for (var kk=0;kk<EDGES.length;kk++){
      var p=POS[EDGES[kk][0]], q=POS[EDGES[kk][1]];
      var mx=(p[0]+q[0])/2, my=(p[1]+q[1])/2;
      var ddx=q[0]-p[0], ddy=q[1]-p[1], L=Math.hypot(ddx,ddy)||1;
      var ox=-ddy/L*11, oy=ddx/L*11;
      ctx.fillStyle=C.text; ctx.fillText(String(EDGES[kk][2]), mx+ox, my+oy);
    }
    for (var i=0;i<N;i++){
      var active = (i === k);
      circle(POS[i][0],POS[i][1],R);
      ctx.fillStyle = active ? '#f2b705' : '#ffffff'; ctx.fill();
      ctx.strokeStyle = active ? '#d99a00' : '#1f2328';
      ctx.lineWidth = active ? 2.2 : 1.6; ctx.stroke();
      ctx.fillStyle='#1f2328'; ctx.font='600 15px sans-serif'; ctx.textAlign='center'; ctx.textBaseline='middle';
      ctx.fillText('V'+i, POS[i][0], POS[i][1]);
    }
  }
  var CW=29, CH=27;
  function drawMatrix(x0,y0,title,data,hl,isP){
    ctx.fillStyle=C.text; ctx.font='bold 12px sans-serif'; ctx.textAlign='left'; ctx.textBaseline='middle';
    ctx.fillText(title, x0, y0-16);
    ctx.fillStyle=C.text; ctx.font='9px sans-serif'; ctx.textAlign='center';
    for (var j=0;j<N;j++) ctx.fillText('V'+j, x0+j*CW+CW/2, y0+CH/2);
    ctx.fillStyle=C.text; ctx.textAlign='right';
    for (var i=0;i<N;i++) ctx.fillText('V'+i, x0-4, y0+CH+i*CH+CH/2);
    for (var r=0;r<N;r++) for (var c=0;c<N;c++){
      var x=x0+c*CW, y=y0+CH+r*CH;
      var h=false;
      if (hl) for (var q=0;q<hl.length;q++) if (hl[q][0]===r && hl[q][1]===c) h=true;
      ctx.fillStyle = h ? C.hl : '#ffffff';
      ctx.fillRect(x,y,CW,CH);
      ctx.strokeStyle = h ? C.hlLine : '#e2e6ee';
      ctx.lineWidth = h ? 1.6 : 0.8;
      ctx.strokeRect(x,y,CW,CH);
      var v = data[r][c];
      ctx.fillStyle = (v===INF) ? '#9aa1ac' : C.text;
      ctx.font = (v>=100? '9px' : '10px') + ' sans-serif';
      ctx.textAlign='center'; ctx.textBaseline='middle';
      ctx.fillText(v===INF ? '∞' : String(v), x+CW/2, y+CH/2);
    }
  }

  var step=0, timer=null, playing=false;

  function draw(){
    ctx.clearRect(0,0,W,H);
    ctx.fillStyle=C.bg; ctx.fillRect(0,0,W,H);
    drawGraph(step);
    var s = snaps[step] || snaps[0];
    var hl = step===0 ? [] : s.up;
    var titleK = step===0 ? 'D⁻¹ / P⁻¹' : ('D'+(step-1)+' / P'+(step-1));
    ctx.fillStyle=C.text; ctx.font='bold 13px sans-serif'; ctx.textAlign='left'; ctx.textBaseline='alphabetic';
    ctx.fillText(titleK, 30, 335);
    drawMatrix(40, 390, 'D', s.d, hl, false);
    drawMatrix(500, 390, 'P', s.p, hl, true);
    var cap;
    if (step===0) cap = '初始：D⁻¹ 为邻接矩阵，P⁻¹[i][j] = j（终点）';
    else if (step<=N) cap = 'k = '+(step-1)+'：以 V'+(step-1)+' 中转，本轮更新 '+(s.up.length?s.up.length+' 个格子':'0 个格子');
    else cap = '结束：D⁸ 为全源最短路，P 记录中转点';
    ctx.fillStyle=C.text; ctx.font='12px sans-serif'; ctx.textAlign='left'; ctx.textBaseline='alphabetic';
    ctx.fillText(cap, 30, 357);
  }

  function setStep(n){
    step = Math.max(0, Math.min(snaps.length-1, n));
    var s = snaps[step] || snaps[0];
    draw();
    document.getElementById('fa-readout').textContent = (step+1)+' / '+snaps.length;
  }
  function stop(){ playing=false; clearInterval(timer); timer=null; document.getElementById('fa-play').innerHTML='&#9654;'; }
  function play(){
    if (playing) { stop(); return; }
    playing=true; document.getElementById('fa-play').innerHTML='&#10074;&#10074;';
    timer=setInterval(function(){ if(step>=snaps.length-1){ stop(); return; } setStep(step+1); }, 1200);
  }

  document.getElementById('fa-prev').onclick=function(){ stop(); setStep(step-1); };
  document.getElementById('fa-next').onclick=function(){ stop(); setStep(step+1); };
  document.getElementById('fa-play').onclick=play;
  window.addEventListener('resize', function(){ draw(); });
  setStep(0);
})();
</script>
```

## 3）代码

```cpp
#include <stdio.h>
#include <stdlib.h>

#define MAXSIZE 20
#define INF 65535

typedef char vertex;
typedef int arc;

typedef struct
{
    vertex vexs[MAXSIZE];
    arc arcs[MAXSIZE][MAXSIZE];
    int vertex_num;
    int edge_num;
} Matrix_Graph;

/* 与 P13 相同的 V0~V8、16 条边的无向图 */
Matrix_Graph* CreateGraph(void)
{
    Matrix_Graph* G = (Matrix_Graph*)malloc(sizeof(Matrix_Graph));
    G->vertex_num = 9;
    G->edge_num = 16;

    for (int i = 0; i < G->vertex_num; i++)
    {
        G->vexs[i] = '0' + i;
        for (int j = 0; j < G->vertex_num; j++)
            G->arcs[i][j] = (i == j) ? 0 : INF;
    }

    int edges[16][3] = {
        {0,1,1},{0,2,5},{1,2,3},{1,3,7},{1,4,5},{2,4,1},{2,5,7},{3,4,2},
        {3,6,3},{4,5,3},{4,6,6},{4,7,9},{5,7,5},{6,7,2},{6,8,7},{7,8,4}
    };
    for (int k = 0; k < G->edge_num; k++)
    {
        int u = edges[k][0], v = edges[k][1], w = edges[k][2];
        G->arcs[u][v] = w;
        G->arcs[v][u] = w;
    }
    return G;
}

void Floyd(Matrix_Graph* G, int dist[][MAXSIZE], int path[][MAXSIZE])
{
    int i, j, k;
    for (i = 0; i < G->vertex_num; i++)
    {
        for (j = 0; j < G->vertex_num; j++)
        {
            dist[i][j] = G->arcs[i][j];
            path[i][j] = j;
        }
    }

    for (k = 0; k < G->vertex_num; k++)
    {
        for (i = 0; i < G->vertex_num; i++)
        {
            for (j = 0; j < G->vertex_num; j++)
            {
                if (dist[i][k] + dist[k][j] < dist[i][j])
                {
                    dist[i][j] = dist[i][k] + dist[k][j];
                    path[i][j] = k;
                }
            }
        }
    }
}

void PrintMatrix(int mat[][MAXSIZE], int n, const char* name)
{
    printf("%s：\n", name);
    for (int i = 0; i < n; i++)
    {
        for (int j = 0; j < n; j++)
            printf("%6d", mat[i][j]);
        printf("\n");
    }
}

int main(void)
{
    Matrix_Graph* G = CreateGraph();
    int dist[MAXSIZE][MAXSIZE];
    int path[MAXSIZE][MAXSIZE];

    Floyd(G, dist, path);
    PrintMatrix(dist, G->vertex_num, "D8");
    PrintMatrix(path, G->vertex_num, "P8");

    free(G);
    return 0;
}
```
