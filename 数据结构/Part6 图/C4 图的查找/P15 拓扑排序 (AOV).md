在一个表示工程的有向图中，用顶点表示活动，用弧表示活动之间的优先级，这样的有向图为顶点表示活动的网，称作：AOV网 (Activity On Vertex Network)

>e.g. 一个大型项目，拆解成若干个小的任务。这些小任务之间可能出现前后关系：必须先完成前置的一个小任务，才能做下一个小任务

![[拓扑排序.png|400]]

>\[注]：这里需要注意拓扑排序必须是有向无环图，这样才能总有入度为 0 的顶点

> e.g. 比如我想完成 v4 这个任务，我就必须先完成 v0、v1 这两个前置任务，且它们两个的共同特征是：入度为 0

代码思路：持续寻找入度为 0 的顶点，然后入栈、出栈

## 1）动画
```viz
<style>
.tp-stage{border:1px solid #e3e7ef;background:#fbfbfd;border-radius:10px;padding:8px}
.tp-bar{display:flex;gap:10px;align-items:center;justify-content:center;margin-top:8px}
.tp-bar button{width:34px;height:34px;border-radius:50%;border:1px solid #d9dde5;background:#fff;cursor:pointer;font-size:12px;color:#1f2328}
.tp-bar button:hover{background:#f2f4f8}
.tp-bar span{font-size:12px;color:#5f6670;min-width:64px;text-align:center}
</style>
<div class="tp-stage"><canvas id="tp-canvas" width="980" height="560"></canvas></div>
<div class="tp-bar">
  <button id="tp-prev">⏮</button>
  <button id="tp-play">▶</button>
  <button id="tp-next">⏭</button>
  <span id="tp-readout">1 / 1</span>
</div>
<script>
(function(){
  var cv=document.getElementById('tp-canvas'), ctx=cv.getContext('2d');
  var W=980, H=560;
  var N=14;
  var EDGES=[[0,4],[0,5],[0,11],[1,2],[1,4],[1,8],[3,2],[3,13],[2,6],[2,9],[2,5],[6,5],[4,7],[5,8],[5,12],[8,7],[9,10],[12,9],[10,13],[9,11]];
  var GX=[[70,60],[290,60],[500,60],[700,60],[170,195],[400,195],[610,195],[85,325],[290,325],[500,325],[690,325],[180,455],[400,455],[620,455]];
  var C={line:'#1f2328', gray:'#c9ced6', text:'#1f2328', sub:'#5f6670', orange:'#f2b705', fade:'#f9dfae', removed:'#ececec'};
  var R=22;
  var adj=[], indeg0=[];
  for(var i=0;i<N;i++){adj.push([]); indeg0.push(0);}
  for(var e=0;e<EDGES.length;e++){adj[EDGES[e][0]].push(EDGES[e][1]); indeg0[EDGES[e][1]]++;}

  function simulate(){
    var indeg=indeg0.slice(), stack=[], removed=[], frames=[];
    frames.push({stack:[], removed:[], fade:-1, caption:'初始 AOV 网：先统计各顶点入度'});
    for(var i=0;i<N;i++) if(indeg[i]===0) stack.push(i);
    var names=stack.map(function(v){return 'V'+v;}).join('、');
    frames.push({stack:stack.slice(), removed:[], fade:-1, caption:'入度为 0 的顶点：'+names+'，依次入栈'});
    while(stack.length){
      var v=stack[stack.length-1];
      frames.push({stack:stack.slice(), removed:removed.slice(), fade:v, caption:'弹出栈顶 V'+v});
      stack.pop(); removed.push(v);
      var add=[];
      for(var k=0;k<adj[v].length;k++){
        var w=adj[v][k];
        indeg[w]--;
        if(indeg[w]===0){stack.push(w); add.push(w);}
      }
      var cap='V'+v+' 出栈';
      if(add.length) cap += '，'+add.map(function(x){return 'V'+x;}).join('、')+' 入度为 0，入栈';
      frames.push({stack:stack.slice(), removed:removed.slice(), fade:-1, caption:cap});
    }
    var order=[]; for(var m=0;m<removed.length;m++) order.push('V'+removed[m]);
    frames.push({stack:[], removed:removed.slice(), fade:-1, caption:'拓扑序列：'+order.join(' → ')});
    return frames;
  }
  var FRAMES=simulate();

  function arrow(a,b){
    var dx=b[0]-a[0], dy=b[1]-a[1], len=Math.hypot(dx,dy)||1;
    var ux=dx/len, uy=dy/len;
    var sx=a[0]+ux*(R-2), sy=a[1]+uy*(R-2);
    var ex=b[0]-ux*(R-2), ey=b[1]-uy*(R-2);
    ctx.beginPath(); ctx.moveTo(sx,sy); ctx.lineTo(ex,ey); ctx.stroke();
    var hx=ex-ux*9, hy=ey-uy*9;
    ctx.beginPath(); ctx.moveTo(ex,ey); ctx.lineTo(hx-uy*4,hy+ux*4); ctx.lineTo(hx+uy*4,hy-ux*4); ctx.closePath(); ctx.fill();
  }

  function draw(step){
    ctx.clearRect(0,0,W,H);
    var f=FRAMES[step];
    var inStack={}; for(var s=0;s<f.stack.length;s++) inStack[f.stack[s]]=1;
    var removed={}; for(var r=0;r<f.removed.length;r++) removed[f.removed[r]]=1;
    ctx.lineWidth=1.8;
    for(var e=0;e<EDGES.length;e++){
      var u=EDGES[e][0], v=EDGES[e][1];
      var dim = removed[u] || (f.fade === u);
      ctx.strokeStyle = dim ? '#d9dde5' : C.line;
      ctx.fillStyle = dim ? '#d9dde5' : C.line;
      arrow(GX[u],GX[v]);
    }
    for(var i=0;i<N;i++){
      var x=GX[i][0], y=GX[i][1];
      var fill='#ffffff', stroke=C.line, txt=C.text;
      if(removed[i]){fill=C.removed; stroke=C.gray; txt='#9aa1ab';}
      else if(f.fade===i){fill=C.fade; stroke='#d99a00';}
      else if(inStack[i]){fill=C.orange; stroke='#d99a00';}
      ctx.beginPath(); ctx.arc(x,y,R,0,Math.PI*2); ctx.fillStyle=fill; ctx.fill();
      ctx.strokeStyle=stroke; ctx.lineWidth=1.8; ctx.stroke();
      ctx.fillStyle=txt; ctx.font='600 15px sans-serif'; ctx.textAlign='center'; ctx.textBaseline='middle';
      ctx.fillText('V'+i,x,y);
    }
    // 栈
    var px=846, pw=104, cellH=34, bottom=462;
    ctx.strokeStyle='#1f2328'; ctx.lineWidth=1.6;
    ctx.strokeRect(px, 120, pw, bottom-120);
    ctx.fillStyle=C.sub; ctx.font='12px sans-serif'; ctx.textAlign='left';
    ctx.fillText('栈', px, 108);
    var eased = ease(animT);
    var fall = animT*animT;
    for(var t=0;t<f.stack.length;t++){
      var vv=f.stack[t];
      var yy=bottom-(t+1)*cellH;
      var alpha=1;
      if(animDir===1 && vv===animNode && animT<1){ yy -= (1-fall)*70; alpha=Math.min(1,animT*2.5); }
      ctx.globalAlpha=alpha;
      ctx.fillStyle = (f.fade===vv)? C.fade : C.orange;
      ctx.fillRect(px+1,yy+1,pw-2,cellH-2);
      ctx.strokeStyle='#1f2328'; ctx.lineWidth=1.2; ctx.strokeRect(px+1,yy+1,pw-2,cellH-2);
      ctx.fillStyle=C.text; ctx.font='600 14px sans-serif'; ctx.textAlign='center'; ctx.textBaseline='middle';
      ctx.fillText('V'+vv, px+pw/2, yy+cellH/2);
      ctx.globalAlpha=1;
    }
    if(animDir===-1 && animT<1 && animNode>=0){
      var gy=bottom-(animPrevIndex+1)*cellH - eased*90;
      ctx.globalAlpha=1-eased;
      ctx.fillStyle=C.fade;
      ctx.fillRect(px+1,gy+1,pw-2,cellH-2);
      ctx.strokeStyle='#d99a00'; ctx.lineWidth=1.2; ctx.strokeRect(px+1,gy+1,pw-2,cellH-2);
      ctx.fillStyle=C.text; ctx.font='600 14px sans-serif'; ctx.textAlign='center'; ctx.textBaseline='middle';
      ctx.fillText('V'+animNode, px+pw/2, gy+cellH/2);
      ctx.globalAlpha=1;
    }
    ctx.fillStyle=C.text; ctx.font='13px sans-serif'; ctx.textAlign='left';
    ctx.fillText(f.caption, 24, 532);
  }

  var step=0;
  var readout=document.getElementById('tp-readout');
  var timer=null;
  var animT=1, animDir=0, animNode=-1, animPrevIndex=0, animSeq=0;
  function ease(x){return 1-Math.pow(1-x,3);}
  function render(){ draw(step); readout.textContent=(step+1)+' / '+FRAMES.length; }
  function go(ns){
    if(ns<0 || ns>=FRAMES.length || ns===step) return;
    var prev=FRAMES[step], nxt=FRAMES[ns];
    var added = nxt.stack.filter(function(v){return prev.stack.indexOf(v)<0;});
    var removed = prev.stack.filter(function(v){return nxt.stack.indexOf(v)<0;});
    if(added.length){ animDir=1; animNode=added[added.length-1]; }
    else if(removed.length){ animDir=-1; animNode=removed[removed.length-1]; animPrevIndex=prev.stack.indexOf(animNode); }
    else { animDir=0; animNode=-1; }
    step=ns; animT=0;
    var my=++animSeq, t0=null;
    function tick(now){
      if(my!==animSeq) return;
      if(t0===null) t0=now;
      animT=Math.min(1,(now-t0)/360);
      render();
      if(animT<1) requestAnimationFrame(tick);
    }
    requestAnimationFrame(tick);
  }
  function next(){ go(step+1); }
  function prev(){ go(step-1); }
  function play(){
    if(timer){clearInterval(timer); timer=null; document.getElementById('tp-play').textContent='▶'; return;}
    document.getElementById('tp-play').textContent='⏸';
    timer=setInterval(function(){ if(step>=FRAMES.length-1){clearInterval(timer); timer=null; document.getElementById('tp-play').textContent='▶'; return;} go(step+1); },1200);
  }
  document.getElementById('tp-next').addEventListener('click',next);
  document.getElementById('tp-prev').addEventListener('click',prev);
  document.getElementById('tp-play').addEventListener('click',play);
  render();
})();
</script>
```

## 2）代码
邻接表用 `vector<vector<int>>`，栈用 `stack<int>`：

```cpp
#include <iostream>
#include <vector>
#include <stack>
using namespace std;

int main()
{
    const int n = 14;
    vector<vector<int>> adj(n);   // 邻接表：adj[u] 存 u 的所有后继
    vector<int> indeg(n, 0);      // 每个顶点的入度

    auto addEdge = [&](int u, int v) {
        adj[u].push_back(v);
        indeg[v]++;
    };

    // 按图中 20 条有向边建图
    addEdge(0, 4);  addEdge(0, 5);  addEdge(0, 11);
    addEdge(1, 2);  addEdge(1, 4);  addEdge(1, 8);
    addEdge(2, 5);  addEdge(2, 6);  addEdge(2, 9);
    addEdge(3, 2);  addEdge(3, 13);
    addEdge(4, 7);
    addEdge(5, 8);  addEdge(5, 12);
    addEdge(6, 5);
    addEdge(8, 7);
    addEdge(9, 10); addEdge(9, 11);
    addEdge(10, 13);
    addEdge(12, 9);

    // 入度为 0 的顶点先入栈
    stack<int> st;
    for (int i = 0; i < n; i++)
        if (indeg[i] == 0) st.push(i);

    vector<int> order;
    while (!st.empty())
    {
        int u = st.top();
        st.pop();
        order.push_back(u);          // 出栈即加入拓扑序列

        // 删除 u 的所有出边，后继入度减 1
        for (int v : adj[u])
            if (--indeg[v] == 0)
                st.push(v);          // 新的 0 入度顶点入栈
    }

    if ((int)order.size() != n)      // 有环
    {
        cout << "图中存在环，不存在拓扑序列" << endl;
        return 0;
    }

    for (int i = 0; i < n; i++)
    {
        if (i) cout << " -> ";
        cout << "V" << order[i];
    }
    cout << endl;

    return 0;
}
```

时间复杂度 `O(n + e)`，空间复杂度 `O(n + e)`。
