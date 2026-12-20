<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<title>DG OPEN WORLD — Prototype 01</title>
<style>
*{box-sizing:border-box}html,body{margin:0;width:100%;height:100%;overflow:hidden;background:#07111b;color:#fff;font-family:system-ui,Arial}
#game{position:fixed;inset:0}canvas{display:block}
#hud{position:fixed;inset:0;pointer-events:none;padding:16px;display:flex;flex-direction:column;justify-content:space-between;text-shadow:0 2px 8px #000}
.top{display:flex;justify-content:space-between;align-items:flex-start;gap:12px}.brand{font-weight:900;letter-spacing:2px;font-size:clamp(18px,4vw,28px)}.sub{font-size:11px;letter-spacing:2px;color:#a8c7d8}
.panel{background:#071521bb;border:1px solid #75d6d477;border-radius:12px;padding:10px 13px;backdrop-filter:blur(8px);font-size:12px;max-width:260px}
#mission{align-self:flex-start;margin-top:12px}#status{align-self:flex-end;text-align:right}
.bottom{display:flex;justify-content:space-between;align-items:end;gap:12px}
#hint{max-width:260px}.pill{display:inline-block;border:1px solid #79e3d0;border-radius:20px;padding:4px 9px;color:#9df4e4;font-size:10px;margin-top:6px}
#mobile{display:none;pointer-events:auto;gap:8px;align-items:end}
.pad{display:grid;grid-template-columns:repeat(3,44px);grid-template-rows:repeat(2,44px);gap:5px}
.ctrl{border:1px solid #ffffff66;background:#071521bb;color:white;border-radius:12px;font-size:18px;touch-action:none}
#mobile .actions{display:flex;gap:8px}
#mobile .actions button{width:54px;height:54px;font-size:11px}
@media(max-width:700px){#mobile{display:flex}.panel{font-size:10px;padding:8px}.top{align-items:flex-start}#hint{display:none}}
#loading{position:fixed;inset:0;display:grid;place-items:center;background:#07111b;z-index:5;font-weight:800;letter-spacing:3px}
</style>
</head>
<body>
<div id="loading">DG OPEN WORLD <small style="display:block;text-align:center;color:#83d8cb;font-weight:500;letter-spacing:1px">LOADING WORLD…</small></div>
<div id="game"></div>
<div id="hud">
 <div class="top">
  <div><div class="brand">DG <span style="color:#78e5d2">OPEN WORLD</span></div><div class="sub">GLOBAL EXPLORER · PROTOTYPE 01</div>
   <div id="mission" class="panel">MISSION 01 · FIRST CONTACT<br><span style="color:#9ce9dc">Reach the glowing beacon.</span></div>
  </div>
  <div id="status" class="panel">REGION: <b id="region">INDIA</b><br>MODE: EXPLORATION<br><span class="pill">FREE ROAM</span></div>
 </div>
 <div class="bottom">
  <div id="hint" class="panel">MOVE: WASD / ARROW KEYS<br>LOOK: DRAG / MOUSE<br>Explore the regions and find the beacon.</div>
  <div id="mobile">
   <div class="pad">
    <button class="ctrl" data-key="ArrowLeft">◀</button><button class="ctrl" data-key="ArrowUp">▲</button><button class="ctrl" data-key="ArrowRight">▶</button>
    <span></span><button class="ctrl" data-key="ArrowDown">▼</button><span></span>
   </div>
   <div class="actions"><button class="ctrl" id="jump">JUMP</button></div>
  </div>
 </div>
</div>
<script type="module">
import * as THREE from 'https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js';
const root=document.querySelector('#game');
const scene=new THREE.Scene(); scene.background=new THREE.Color(0x87b9c7); scene.fog=new THREE.Fog(0x87b9c7,45,150);
const camera=new THREE.PerspectiveCamera(65,innerWidth/innerHeight,.1,500);
const renderer=new THREE.WebGLRenderer({antialias:true}); renderer.setPixelRatio(Math.min(devicePixelRatio,2)); renderer.setSize(innerWidth,innerHeight); renderer.shadowMap.enabled=true; root.appendChild(renderer.domElement);
scene.add(new THREE.HemisphereLight(0xc9eaff,0x4b583e,2));
const sun=new THREE.DirectionalLight(0xfff0d2,2.2); sun.position.set(-35,60,25); sun.castShadow=true; scene.add(sun);
const mat=(c)=>new THREE.MeshStandardMaterial({color:c,roughness:.9});
const ground= new THREE.Mesh(new THREE.PlaneGeometry(300,300),mat(0x547c4a)); ground.rotation.x=-Math.PI/2; ground.receiveShadow=true; scene.add(ground);
// Roads
function road(x,z,w,d){const m=new THREE.Mesh(new THREE.BoxGeometry(w,.12,d),mat(0x303943));m.position.set(x,.07,z);scene.add(m)}
road(0,0,12,220);road(0,0,220,12);
for(let i=-90;i<=90;i+=30){road(i,0,5,220);road(0,i,220,5)}
// city blocks and buildings
for(let x=-85;x<=85;x+=18)for(let z=-85;z<=85;z+=18){
 if(Math.abs(x)<20||Math.abs(z)<20)continue;
 const h=5+Math.random()*22,w=7+Math.random()*5,d=7+Math.random()*5;
 const b=new THREE.Mesh(new THREE.BoxGeometry(w,h,d),mat([0x9aabb3,0xb6a18b,0x788e9c,0x8c9b77][Math.floor(Math.random()*4)]));
 b.position.set(x,h/2,z);b.castShadow=true;b.receiveShadow=true;scene.add(b);
}
// trees around outer zones
for(let i=0;i<170;i++){const x=(Math.random()-.5)*270,z=(Math.random()-.5)*270;if(Math.abs(x)<105&&Math.abs(z)<105)continue;
 const trunk=new THREE.Mesh(new THREE.CylinderGeometry(.25,.35,2,6),mat(0x60452d));trunk.position.set(x,1,z);scene.add(trunk);
 const crown=new THREE.Mesh(new THREE.ConeGeometry(2.1,5,7),mat(0x245d3c));crown.position.set(x,4,z);crown.castShadow=true;scene.add(crown)}
// distant region gates / landmarks
const regions=[
 {name:'INDIA',x:0,z:0,color:0x28d6b0},
 {name:'EUROPE',x:95,z:0,color:0x78aaff},
 {name:'JAPAN',x:0,z:95,color:0xff7995},
 {name:'DESERT KINGDOM',x:-95,z:0,color:0xe8b85b},
 {name:'WILD FRONTIER',x:0,z:-95,color:0x9de06e}
];
for(const r of regions){const ring=new THREE.Mesh(new THREE.TorusGeometry(8,.45,10,48),new THREE.MeshStandardMaterial({color:r.color,emissive:r.color,emissiveIntensity:.45}));ring.rotation.x=Math.PI/2;ring.position.set(r.x,.5,r.z);scene.add(ring);
 const pole=new THREE.Mesh(new THREE.CylinderGeometry(.18,.18,10,8),mat(0x29333a));pole.position.set(r.x,5,r.z);scene.add(pole);
 const flag=new THREE.Mesh(new THREE.BoxGeometry(4,2.2,.12),new THREE.MeshStandardMaterial({color:r.color,emissive:r.color,emissiveIntensity:.25}));flag.position.set(r.x+2,8.4,r.z);scene.add(flag);
}
// player
const player=new THREE.Group();
const body=new THREE.Mesh(new THREE.CapsuleGeometry(.65,1.1,4,8),mat(0x203b5b));body.position.y=1.25;body.castShadow=true;player.add(body);
const head=new THREE.Mesh(new THREE.SphereGeometry(.42,16,12),mat(0xc98f69));head.position.y=2.35;player.add(head);
const pack=new THREE.Mesh(new THREE.BoxGeometry(.7,.8,.35),mat(0x13a58c));pack.position.set(0,1.35,-.48);player.add(pack);
player.position.set(0,0,18);scene.add(player);
// beacon
const beacon=new THREE.Group();const orb=new THREE.Mesh(new THREE.SphereGeometry(1.2,20,16),new THREE.MeshStandardMaterial({color:0x65ffe1,emissive:0x16c9a5,emissiveIntensity:2}));orb.position.y=3;beacon.add(orb);
const base=new THREE.Mesh(new THREE.CylinderGeometry(2,2,.3,24),mat(0x1a7668));base.position.y=.15;beacon.add(base);beacon.position.set(28,0,-28);scene.add(beacon);
const keys={};addEventListener('keydown',e=>{keys[e.key.toLowerCase()]=true;keys[e.key]=true});addEventListener('keyup',e=>{keys[e.key.toLowerCase()]=false;keys[e.key]=false});
document.querySelectorAll('[data-key]').forEach(b=>{const k=b.dataset.key;b.addEventListener('pointerdown',e=>{e.preventDefault();keys[k]=true});['pointerup','pointerleave','pointercancel'].forEach(ev=>b.addEventListener(ev,()=>keys[k]=false))});
let jumpV=0, yaw=0, pitch=.25, dragging=false,lastX=0,lastY=0;
document.querySelector('#jump').addEventListener('pointerdown',()=>{if(player.position.y<.05)jumpV=7});
renderer.domElement.addEventListener('pointerdown',e=>{dragging=true;lastX=e.clientX;lastY=e.clientY});
addEventListener('pointerup',()=>dragging=false);
addEventListener('pointermove',e=>{if(!dragging)return;yaw-=(e.clientX-lastX)*.005;pitch=Math.max(-.1,Math.min(.8,pitch+(e.clientY-lastY)*.003));lastX=e.clientX;lastY=e.clientY});
let completed=false;
const clock=new THREE.Clock();
function animate(){requestAnimationFrame(animate);const dt=Math.min(clock.getDelta(),.04);
 const f=(keys.w||keys.ArrowUp?1:0)-(keys.s||keys.ArrowDown?1:0),s=(keys.d||keys.ArrowRight?1:0)-(keys.a||keys.ArrowLeft?1:0);
 const dir=new THREE.Vector3(s,0,-f);if(dir.lengthSq()>0){dir.normalize().applyAxisAngle(new THREE.Vector3(0,1,0),yaw);player.position.addScaledVector(dir,dt*12);player.rotation.y=Math.atan2(dir.x,dir.z)}
 jumpV-=20*dt;player.position.y=Math.max(0,player.position.y+jumpV*dt);if(player.position.y===0)jumpV=0;
 player.position.x=THREE.MathUtils.clamp(player.position.x,-138,138);player.position.z=THREE.MathUtils.clamp(player.position.z,-138,138);
 const desired=new THREE.Vector3(player.position.x+Math.sin(yaw)*12,player.position.y+6+pitch*4,player.position.z+Math.cos(yaw)*12);
 camera.position.lerp(desired,1-Math.pow(.001,dt));camera.lookAt(player.position.x,player.position.y+1.3,player.position.z);
 orb.rotation.y+=dt;orb.position.y=3+Math.sin(clock.elapsedTime*2)*.35;
 let nearest=regions.reduce((a,b)=>Math.hypot(player.position.x-b.x,player.position.z-b.z)<Math.hypot(player.position.x-a.x,player.position.z-a.z)?b:a);
 document.querySelector('#region').textContent=nearest.name;
 if(!completed&&player.position.distanceTo(beacon.position)<5){completed=true;document.querySelector('#mission').innerHTML='MISSION COMPLETE ✓<br><span style="color:#9ce9dc">First beacon discovered. Keep exploring!</span>'}
 renderer.render(scene,camera)}
animate();document.querySelector('#loading').style.display='none';
addEventListener('resize',()=>{camera.aspect=innerWidth/innerHeight;camera.updateProjectionMatrix();renderer.setSize(innerWidth,innerHeight)});
</script>
</body></html>
