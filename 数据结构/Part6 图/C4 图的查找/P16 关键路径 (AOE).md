在一个表示工程的带权有向图中，用顶点表示事件，用有向边表示活动，用边上的权值表示活动的持续时间，这种有向图的边表示活动的网，称为：AOE (Activity On Edge Network)

![[关键路径.png|400]]

etv：事件最早发生时间 (Earliest Time of Vertex) 
(从前往后推导)
![[事件最早发生时间.png|100]]
> e.g. v3 最早什么时候发生？即：evt\[1]=3，evt\[2]=4，evt\[3]=？
> 分析：v3想启动，v1和v2都必须完成：etv\[3] = Max(3+5，4+8) = 12

ltv：事件最晚发生时间 (Lastest Time of Vertex) 
(从后往前推导)
![[事件最晚发生时间_1.png|130]]
> e.g. v6 和 v8 最晚什么时候发生？即：evt\[9]=27，ltv\[6]=？
> 分析：v9要27天完成，v6要24天完成，那么v6最晚在25天时完成；v8要24天完成，那么v8最晚在24天时完成；故：ltv\[6] = 27 - 2 = 25，ltv\[8] = 24

![[事件最晚发生时间_2.png|200]]
>e.g. v4 最晚什么时候发生？即：ltv\[6]=25，ltv\[7]=19，\tv\[4]=？
>分析：v4zui，v1和v2都必须完成：etv\[3] = Max(3+5，4+8) = 12

## 1）动画

```viz
<style>
.kp-stage{background:#fbfbfd;border:1px solid #e3e7ef;border-radius:10px;padding:8px}
.kp-bar{display:flex;gap:10px;align-items:center;justify-content:center;margin-top:8px}
.kp-bar button{width:34px;height:34px;border-radius:50%;border:1px solid #d9dde5;background:#fff;cursor:pointer;font-size:12px;color:#1f2328}
.kp-bar span{font-size:12px;color:#5f6670;min-width:56px;text-align:center}
</style>
<div class="kp-stage"><canvas id="kp-canvas" width="900" height="615"></canvas></div>
<div class="kp-bar">
  <button id="kp-prev">⏮</button>
  <button id="kp-play">▶</button>
  <button id="kp-next">⏭</button>
  <span id="kp-readout">1 / 4</span>
</div>
<script>
(function(){
  var cv=document.getElementById('kp-canvas'), ctx=cv.getContext('2d');
  var W=900,H=615;
  var POS=[[60,190],[180,60],[180,320],[300,190],[420,60],[420,320],[640,60],[530,190],[640,320],[800,190]];
  var NAMES=['V0','V1','V2','V3','V4','V5','V6','V7','V8','V9'];
  var E=[[0,1,3],[0,2,4],[1,3,5],[1,4,6],[2,3,8],[2,5,7],[3,4,3],[4,6,9],[4,7,4],[5,7,6],[6,9,2],[7,8,5],[8,9,3]];
  var etv=[0,3,4,12,15,11,24,19,24,27];
  var ltv=[0,7,4,12,15,13,25,19,24,27];
  var CRIT=[[0,2],[2,3],[3,4],[4,7],[7,8],[8,9]];
  var R=24, C={line:'#1f2328', text:'#1f2328', sub:'#5f6670', red:'#e03131', yellow:'#f2d16b', gray:'#c3c9d2'};

  function line(a,b,color,w){ctx.beginPath();ctx.moveTo(a[0],a[1]);ctx.lineTo(b[0],b[1]);ctx.strokeStyle=color;ctx.lineWidth=w;ctx.stroke();}
  function arrow(a,b,color,w){
    line(a,b,color,w);
    var ang=Math.atan2(b[1]-a[1],b[0]-a[0]);
    var ex=b[0]-Math.cos(ang)*(R-2), ey=b[1]-Math.sin(ang)*(R-2);
    var hx=ex-Math.cos(ang)*10, hy=ey-Math.sin(ang)*10;
    ctx.beginPath(); ctx.moveTo(ex,ey);
    ctx.lineTo(hx-Math.sin(ang)*4, hy+Math.cos(ang)*4);
    ctx.lineTo(hx+Math.sin(ang)*4, hy-Math.cos(ang)*4);
    ctx.closePath(); ctx.fillStyle=color; ctx.fill();
  }
  function isCrit(u,v){
    for(var i=0;i<CRIT.length;i++) if(CRIT[i][0]===u && CRIT[i][1]===v) return true;
    return false;
  }
  function drawGraph(step){
    var critical = step===3;
    for(var i=0;i<E.length;i++){
      var u=E[i][0], v=E[i][1], w=E[i][2];
      var a=POS[u], b=POS[v];
      var dx=b[0]-a[0], dy=b[1]-a[1], L=Math.hypot(dx,dy)||1;
      var hot=critical && isCrit(u,v);
      var col=hot?C.red:(critical?C.gray:C.line);
      arrow([a[0]+dx/L*(R-1),a[1]+dy/L*(R-1)],[b[0]-dx/L*(R-1),b[1]-dy/L*(R-1)],col,hot?3:1.8);
      var mx=(a[0]+b[0])/2, my=(a[1]+b[1])/2, ox=-dy/L*12, oy=dx/L*12;
      ctx.fillStyle=critical&&!hot?C.gray:C.text; ctx.font='13px sans-serif'; ctx.textAlign='center'; ctx.textBaseline='middle';
      ctx.fillText(String(w), mx+ox, my+oy);
    }
    for(var i2=0;i2<10;i2++){
      var critNode=(etv[i2]===ltv[i2]);
      var fill='#ffffff', stroke=C.line, txt=C.text;
      if(critical){
        if(critNode){fill='#f2b705'; stroke='#d99a00';}
        else {fill='#ffffff'; stroke=C.gray; txt=C.gray;}
      }
      ctx.beginPath(); ctx.arc(POS[i2][0],POS[i2][1],R,0,Math.PI*2);
      ctx.fillStyle=fill; ctx.fill(); ctx.strokeStyle=stroke; ctx.lineWidth=1.8; ctx.stroke();
      ctx.fillStyle=txt; ctx.font='600 15px sans-serif'; ctx.textAlign='center'; ctx.textBaseline='middle';
      ctx.fillText(NAMES[i2],POS[i2][0],POS[i2][1]);
      if(i2<revealE){
        ctx.font='600 13px sans-serif'; ctx.fillStyle='#e8590c';
        ctx.fillText('etv='+etv[i2], POS[i2][0], POS[i2][1]-R-10);
      }
      if(i2>=10-revealL){
        ctx.font='600 13px sans-serif'; ctx.fillStyle='#2563eb';
        ctx.fillText('ltv='+ltv[i2], POS[i2][0], POS[i2][1]+R+12);
      }
    }
  }
  var revealE=0, revealL=0, fillTimer=null;
  function clearFill(){ if(fillTimer){ clearInterval(fillTimer); fillTimer=null; } }
  function drawTable(step){
    var x=25,y=420,cw=78,rh=34,cols=10,rows=3;
    ctx.fillStyle=C.text; ctx.font='14px sans-serif'; ctx.textAlign='center'; ctx.textBaseline='middle';
    ctx.fillText('etv', x+30, y+rh*1.5);
    ctx.fillText('ltv', x+30, y+rh*2.5);
    for(var c=0;c<cols;c++){
      var cx=x+60+c*cw, cy=y;
      var eq=(etv[c]===ltv[c]);
      if(step>=3 && eq){ ctx.fillStyle=C.yellow; ctx.fillRect(cx,y+rh,cw,rh*2); }
      ctx.fillStyle=C.text;
      ctx.fillText(NAMES[c], cx+cw/2, cy+rh/2);
      if(c<revealE) ctx.fillText(String(etv[c]), cx+cw/2, cy+rh*1.5);
      if(c>=10-revealL) ctx.fillText(String(ltv[c]), cx+cw/2, cy+rh*2.5);
    }
    ctx.strokeStyle='#9aa1ab'; ctx.lineWidth=1.2;
    ctx.strokeRect(x,y,60+cols*cw,rh*rows);
    for(var r=1;r<rows;r++){ line([x,y+r*rh],[x+60+cols*cw,y+r*rh],'#9aa1ab',1.2); }
    for(var c2=0;c2<=cols;c2++){ line([x+60+c2*cw,y],[x+60+c2*cw,y+rh*rows],'#9aa1ab',1.2); }
    line([x+60,y],[x+60,y+rh*rows],'#9aa1ab',1.2);
  }
  function draw(step){
    ctx.clearRect(0,0,W,H);
    drawGraph(step);
    drawTable(step);
    ctx.fillStyle=C.sub; ctx.font='12px sans-serif'; ctx.textAlign='left'; ctx.textBaseline='middle';
    var tips=['按 AOE 网求 etv / ltv','从源点正推，依次填入 etv','从汇点逆推，依次填入 ltv；黄色列 etv = ltv','关键路径：V0→V2→V3→V4→V7→V8→V9'];
    ctx.fillText(tips[step], 24, 600);
  }
  var step=0, readout=document.getElementById('kp-readout');
  function render(){
    clearFill();
    if(step===0){ revealE=0; revealL=0; draw(step); }
    else if(step===1){
      revealE=0; revealL=0; draw(step);
      fillTimer=setInterval(function(){ if(revealE<10){ revealE++; draw(step); } else clearFill(); }, 160);
    } else if(step===2){
      revealE=10; revealL=0; draw(step);
      fillTimer=setInterval(function(){ if(revealL<10){ revealL++; draw(step); } else clearFill(); }, 160);
    } else {
      revealE=10; revealL=10; draw(step);
    }
    readout.textContent=(step+1)+' / 4';
  }
  var playBtn=document.getElementById('kp-play'), timer=null;
  function stopPlay(){ if(timer){ clearInterval(timer); timer=null; } clearFill(); playBtn.textContent='▶'; }
  function startPlay(){
    if(step>=3){ step=0; }
    playBtn.textContent='⏸';
    render();
    timer=setInterval(function(){
      if(step<3){ step++; render(); }
      else { stopPlay(); }
    }, 1800);
  }
  playBtn.addEventListener('click',function(){ if(timer) stopPlay(); else startPlay(); });
  document.getElementById('kp-next').addEventListener('click',function(){ stopPlay(); if(step<3){ step++; render(); } });
  document.getElementById('kp-prev').addEventListener('click',function(){ stopPlay(); if(step>0){ step--; render(); } });
  render();
})();
</script>
```

关键路径：从其源的点到目标点的路径的最大权值就是关键路径，
本质就是这条路径权值最大最消耗人力物力财力

## 2）代码

```cpp
#include <iostream>
#include <vector>
#include <stack>
#include <algorithm>
using namespace std;

const int N = 10;

struct Edge
{
	int to;   // 弧头
	int w;    // 活动的持续时间
};

vector<Edge> adj[N];   // 邻接表
int indeg[N];          // 入度

int main()
{
	// 13 条活动（弧）：u -> v，权值 w
	int edges[][3] = {
		{0,1,3},  {0,2,4},  {1,3,5},  {1,4,6},  {2,3,8},
		{2,5,7},  {3,4,3},  {4,6,9},  {4,7,4},  {5,7,6},
		{6,9,2},  {7,8,5},  {8,9,3}
	};

	for (int i = 0; i < 13; i++)
	{
		int u = edges[i][0], v = edges[i][1], w = edges[i][2];
		adj[u].push_back({v, w});
		indeg[v]++;
	}

	int etv[N] = {0};       // 事件最早发生时间
	vector<int> topo;       // 拓扑序列

	// 1）拓扑排序，同时正推 etv：etv[v] = max(etv[v], etv[u] + w)
	stack<int> stk;
	for (int i = 0; i < N; i++)
		if (indeg[i] == 0) stk.push(i);

	while (!stk.empty())
	{
		int u = stk.top(); stk.pop();
		topo.push_back(u);

		for (auto &e : adj[u])
		{
			etv[e.to] = max(etv[e.to], etv[u] + e.w);
			if (--indeg[e.to] == 0) stk.push(e.to);
		}
	}

	if ((int)topo.size() != N)
	{
		cout << "图中有环，不是 AOE 网" << endl;
		return 0;
	}

	// 2）按逆拓扑序逆推 ltv：ltv[u] = min(ltv[u], ltv[v] - w)
	int ltv[N];
	int project = etv[N - 1];          // 汇点的 etv 就是总工期
	for (int i = 0; i < N; i++) ltv[i] = project;

	for (int i = N - 1; i >= 0; i--)
	{
		int u = topo[i];
		for (auto &e : adj[u])
			ltv[u] = min(ltv[u], ltv[e.to] - e.w);
	}

	// 3）打印 etv / ltv
	cout << "顶点\t";
	for (int i = 0; i < N; i++) cout << "V" << i << "\t";
	cout << endl;

	cout << "etv\t";
	for (int i = 0; i < N; i++) cout << etv[i] << "\t";
	cout << endl;

	cout << "ltv\t";
	for (int i = 0; i < N; i++) cout << ltv[i] << "\t";
	cout << endl;

	// 4）关键活动：etv[u] + w == etv[v] 且两端 etv == ltv
	cout << "关键活动：" << endl;
	for (int u = 0; u < N; u++)
	{
		for (auto &e : adj[u])
		{
			int v = e.to;
			if (etv[u] == ltv[u] && etv[v] == ltv[v] && etv[u] + e.w == etv[v])
				cout << "V" << u << " -> V" << v
				     << " (w=" << e.w << ")" << endl;
		}
	}

	cout << "总工期 = " << project << endl;
	return 0;
}
```
