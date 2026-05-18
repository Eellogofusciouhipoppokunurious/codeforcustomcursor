ctrl shift I and then go to console at top and then paste the code below into it
(() => {
  /* CLEANUP */
  ["nyan-cursor","cursor-toggle-menu","trail-menu","force-hide-cursor","menu-toggle-button"]
    .forEach(id => { const el=document.getElementById(id); if(el) el.remove(); });
  document.querySelectorAll(".trail-seg").forEach(e=>e.remove());
  window.onmousemove=null;

  let catEnabled=false, trailMode="off", hue=0, lastX=null, lastY=null;
  const segments=[], maxSegments=100;
  let menusVisible=true;

  /* FORCE HIDE ALL CURSOR TYPES */
  function hideRealCursor(){
    if(!document.getElementById("force-hide-cursor")){
      const style=document.createElement("style");
      style.id="force-hide-cursor";
      style.textContent=`
        *, *:hover, *:active, *:focus {
          cursor: none !important;
        }
        input, textarea {
          caret-color: transparent !important;
        }
      `;
      document.head.appendChild(style);
    }
  }
  function showRealCursor(){
    const s=document.getElementById("force-hide-cursor");
    if(s) s.remove();
    document.body.style.cursor="default";
  }

  /* CAT CURSOR */
  const cat=document.createElement("div");
  cat.id="nyan-cursor";
  cat.textContent="🐱";
  Object.assign(cat.style,{
    position:"fixed",fontSize:"40px",pointerEvents:"none",
    zIndex:"999999",transform:"translate(-20px,-20px)",
    userSelect:"none",display:"none"
  });
  document.body.appendChild(cat);

  function enableCat(){ catEnabled=true; hideRealCursor(); cat.style.display="block"; }
  function disableCat(){ catEnabled=false; showRealCursor(); cat.style.display="none"; }

  /* TRAIL COLORS */
  function getTrailColor(){
    if(trailMode==="off") return null;

    if(trailMode==="rainbow"){ hue=(hue+4)%360; return `hsl(${hue},100%,50%)`; }
    if(trailMode==="fire"){ return `hsl(${Math.random()*40},100%,${40+Math.random()*20}%)`; }
    if(trailMode==="ice"){ return `hsl(190,100%,${70+Math.random()*10}%)`; }
    if(trailMode==="glow"){ return `rgba(255,255,0,0.8)`; }
    if(trailMode==="nyan"){ hue=(hue+8)%360; return `hsl(${hue},100%,60%)`; }

    if(trailMode==="pixeldust"){
      return `rgba(0,0,0,0.9)`; 
    }

    return null;
  }

  /* TRAIL DRAWING */
  function addSegment(x,y){
    if(trailMode==="off") return;
    if(lastX===null){ lastX=x; lastY=y; return; }

    const dx=x-lastX, dy=y-lastY, len=Math.sqrt(dx*dx+dy*dy);
    const angle=Math.atan2(dy,dx)*180/Math.PI;

    const seg=document.createElement("div");
    seg.className="trail-seg";

    Object.assign(seg.style,{
      position:"fixed",
      height:"10px",
      borderRadius:"5px",
      pointerEvents:"none",
      zIndex:"999998",
      width:len+"px",
      left:lastX+"px",
      top:(lastY-5)+"px",
      transform:`rotate(${angle}deg)`,
      background:getTrailColor()
    });

    if(trailMode==="pixeldust"){
      seg.style.mixBlendMode="normal";
      seg.style.borderRadius="0px";
      seg.style.height="8px";
      seg.style.width="8px";
      seg.style.left=x+"px";
      seg.style.top=y+"px";
      seg.style.transform="none";
      seg.style.filter="none";
    } else {
      seg.style.mixBlendMode="screen";
    }

    document.body.appendChild(seg);
    segments.push(seg);

    if(segments.length>maxSegments) segments.shift().remove();

    lastX=x; lastY=y;
  }

  /* MOUSE MOVE */
  window.onmousemove=e=>{
    if(catEnabled){
      cat.style.left=e.clientX+"px";
      cat.style.top=e.clientY+"px";
    }
    addSegment(e.clientX,e.clientY);
  };

  /* CURSOR MENU */
  const cursorMenu=document.createElement("div");
  cursorMenu.id="cursor-toggle-menu";
  cursorMenu.style.cssText=`
    position:fixed;top:20px;left:20px;background:rgba(255,255,255,0.9);
    padding:10px;border-radius:8px;color:black;font-family:sans-serif;
    z-index:1000000;cursor:move;
  `;
  cursorMenu.innerHTML=`
    <div style="font-weight:bold;margin-bottom:6px;color:black;">Cursor Menu</div>
    <button id="enableCat" style="margin:5px;padding:6px;cursor:pointer;color:black;">Enable 🐱 Cursor</button>
    <button id="disableCat" style="margin:5px;padding:6px;cursor:pointer;color:black;">Disable Cursor</button>
  `;
  document.body.appendChild(cursorMenu);

  /* DRAG CURSOR MENU */
  let drag1=false,off1X=0,off1Y=0;
  cursorMenu.addEventListener("mousedown",e=>{drag1=true;off1X=e.clientX-cursorMenu.offsetLeft;off1Y=e.clientY-cursorMenu.offsetTop;});
  document.addEventListener("mouseup",()=>drag1=false);
  document.addEventListener("mousemove",e=>{if(drag1){cursorMenu.style.left=e.clientX-off1X+"px";cursorMenu.style.top=e.clientY-off1Y+"px";}});

  document.getElementById("enableCat").onclick=enableCat;
  document.getElementById("disableCat").onclick=disableCat;

  /* TRAIL MENU */
  const trailMenu=document.createElement("div");
  trailMenu.id="trail-menu";
  trailMenu.style.cssText=`
    position:fixed;top:20px;right:20px;background:rgba(255,255,255,0.9);
    padding:10px;border-radius:8px;color:black;font-family:sans-serif;
    z-index:1000000;cursor:move;
  `;
  trailMenu.innerHTML=`
    <div style="font-weight:bold;margin-bottom:6px;color:black;">Effects</div>
    <button data-mode="rainbow" style="color:black;">🌈 Rainbow</button>
    <button data-mode="fire" style="color:black;">🔥 Fire</button>
    <button data-mode="ice" style="color:black;">❄️ Ice</button>
    <button data-mode="glow" style="color:black;">✨ Glow</button>
    <button data-mode="nyan" style="color:black;">🐱 Nyan Trail</button>
    <button data-mode="pixeldust" style="color:black;">⬛ Pixel Dust</button>
    <button data-mode="off" style="color:black;">❌ Turn Off</button>
  `;
  document.body.appendChild(trailMenu);

  /* DRAG TRAIL MENU */
  let drag2=false,off2X=0,off2Y=0;
  trailMenu.addEventListener("mousedown",e=>{drag2=true;off2X=e.clientX-trailMenu.offsetLeft;off2Y=e.clientY-trailMenu.offsetTop;});
  document.addEventListener("mouseup",()=>drag2=false);
  document.addEventListener("mousemove",e=>{if(drag2){trailMenu.style.left=e.clientX-off2X+"px";trailMenu.style.top=e.clientY-off2Y+"px";}});

  trailMenu.addEventListener("click",e=>{
    if(!e.target.dataset.mode) return;
    trailMode=e.target.dataset.mode;
    if(trailMode==="off"){
      segments.forEach(s=>s.remove());
      segments.length=0;
      lastX=null; lastY=null;
    }
  });

  /* ALWAYS-VISIBLE TOGGLE BUTTON */
  const toggleBtn=document.createElement("button");
  toggleBtn.id="menu-toggle-button";
  toggleBtn.textContent="Hide Menus";
  toggleBtn.style.cssText=`
    position:fixed;bottom:20px;left:20px;padding:10px 15px;
    font-size:14px;border-radius:8px;border:none;cursor:pointer;
    z-index:2000000;background:rgba(255,255,255,0.9);color:black;
  `;
  document.body.appendChild(toggleBtn);

  toggleBtn.onclick=()=>{
    menusVisible=!menusVisible;
    cursorMenu.style.display=menusVisible?"block":"none";
    trailMenu.style.display=menusVisible?"block":"none";
    toggleBtn.textContent=menusVisible?"Hide Menus":"Show Menus";
  };
})();

