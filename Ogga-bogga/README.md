import * as THREE from 'three';
import { VRButton } from 'three/addons/webxr/VRButton.js';

const scene = new THREE.Scene();
scene.background = new THREE.Color(0x8fc6df);
scene.fog = new THREE.Fog(0x8fc6df, 24, 65);
const rig = new THREE.Group();
scene.add(rig);
const camera = new THREE.PerspectiveCamera(72, innerWidth/innerHeight, .05, 120);
camera.position.set(0, 1.65, 0);
rig.add(camera);

const renderer = new THREE.WebGLRenderer({antialias:true, powerPreference:'high-performance'});
renderer.setPixelRatio(Math.min(devicePixelRatio, 1.5));
renderer.setSize(innerWidth, innerHeight);
renderer.outputColorSpace = THREE.SRGBColorSpace;
renderer.toneMapping = THREE.ACESFilmicToneMapping;
renderer.toneMappingExposure = 1.1;
renderer.xr.enabled = true;
renderer.xr.setReferenceSpaceType('local-floor');
renderer.shadowMap.enabled = true;
renderer.shadowMap.type = THREE.PCFSoftShadowMap;
document.body.appendChild(renderer.domElement);

scene.add(new THREE.HemisphereLight(0xe7f8ff, 0x55603a, 2.1));
const sun = new THREE.DirectionalLight(0xffedc5, 2.2);
sun.position.set(-9,16,8);
sun.castShadow = true;
sun.shadow.mapSize.set(1024,1024);
sun.shadow.camera.left = -22; sun.shadow.camera.right = 22;
sun.shadow.camera.top = 22; sun.shadow.camera.bottom = -22;
scene.add(sun);

const mat = (c,r=.9)=>new THREE.MeshStandardMaterial({color:c,roughness:r});
const grass=mat(0x739c45), arenaGrass=mat(0x8eae53), stone=mat(0x777b70);
const darkStone=mat(0x4b5148), bark=mat(0x704528), leafA=mat(0x347744);
const leafB=mat(0x5a9648), sand=mat(0xc7a56e);
const ground=new THREE.Mesh(new THREE.PlaneGeometry(110,110),grass);
ground.rotation.x=-Math.PI/2; ground.position.y=-.035; ground.receiveShadow=true; scene.add(ground);
const arena=new THREE.Mesh(new THREE.CircleGeometry(7.6,64),arenaGrass);
arena.rotation.x=-Math.PI/2; arena.position.y=.005; arena.receiveShadow=true; scene.add(arena);
const border=new THREE.Mesh(new THREE.TorusGeometry(7.55,.17,8,64),darkStone);
border.rotation.x=Math.PI/2; border.position.y=.09; scene.add(border);

function addTree(x,z,s=1){
 const trunk=new THREE.Mesh(new THREE.CylinderGeometry(.16*s,.27*s,2.7*s,7),bark);
 trunk.position.set(x,1.35*s,z); trunk.castShadow=true; scene.add(trunk);
 for(let j=0;j<3;j++){
  const crown=new THREE.Mesh(new THREE.IcosahedronGeometry((.85+Math.random()*.2)*s,1),j%2?leafA:leafB);
  crown.position.set(x+(Math.random()-.5)*.65*s,2.75*s+Math.random()*.65*s,z+(Math.random()-.5)*.65*s);
  crown.scale.y=.8; crown.castShadow=true; scene.add(crown);
 }
}
for(let i=0;i<26;i++){
 const a=i/26*Math.PI*2,r=10+Math.random()*3;
 addTree(Math.cos(a)*r,Math.sin(a)*r,.8+Math.random()*.5);
}
function addHut(x,z,s=1){
 const base=new THREE.Mesh(new THREE.CylinderGeometry(.95*s,.95*s,1.45*s,7),sand);
 base.position.set(x,.72*s,z); base.castShadow=true; base.receiveShadow=true; scene.add(base);
 const roof=new THREE.Mesh(new THREE.ConeGeometry(1.25*s,.85*s,7),bark);
 roof.position.set(x,1.78*s,z); roof.castShadow=true; scene.add(roof);
 const door=new THREE.Mesh(new THREE.BoxGeometry(.38*s,.72*s,.08),darkStone);
 door.position.set(x,.36*s,z-.93*s); scene.add(door);
}
addHut(-9,-3,1.1); addHut(9,-3,.95);
for(let i=0;i<18;i++){
 const a=i/18*Math.PI*2,r=7.9+Math.random()*1.2;
 const rock=new THREE.Mesh(new THREE.DodecahedronGeometry(.35+Math.random()*.45,0),i%2?stone:darkStone);
 rock.position.set(Math.cos(a)*r,.24,Math.sin(a)*r);
 rock.rotation.set(Math.random(),Math.random(),Math.random()); rock.castShadow=true; scene.add(rock);
}
for(let i=0;i<18;i++){
 const pebble=new THREE.Mesh(new THREE.DodecahedronGeometry(.12+Math.random()*.16,0),sand);
 const a=Math.random()*Math.PI*2,r=1.8+Math.random()*5.2;
 pebble.position.set(Math.cos(a)*r,.07,Math.sin(a)*r); pebble.castShadow=true; scene.add(pebble);
}

// A small world-space sign keeps the score visible in VR.
const signCanvas=document.createElement('canvas'); signCanvas.width=768; signCanvas.height=256;
const signCtx=signCanvas.getContext('2d');
function drawSign(score){
 signCtx.clearRect(0,0,768,256);
 signCtx.fillStyle='#4b321f'; signCtx.fillRect(0,0,768,256);
 signCtx.fillStyle='#edcf8c'; signCtx.fillRect(10,10,748,236);
 signCtx.textAlign='center'; signCtx.fillStyle='#472d19';
 signCtx.font='bold 70px system-ui'; signCtx.fillText('OGGA BOGGA!',384,98);
 signCtx.font='bold 46px system-ui'; signCtx.fillText('BOOPS: '+score,384,178);
}
drawSign(0);
const signTexture=new THREE.CanvasTexture(signCanvas);
const sign=new THREE.Mesh(new THREE.PlaneGeometry(4.2,1.4),new THREE.MeshBasicMaterial({map:signTexture}));
sign.position.set(0,3.6,-7.6); scene.add(sign);
for(const x of [-1.85,1.85]){
 const post=new THREE.Mesh(new THREE.CylinderGeometry(.09,.12,2.1,6),bark);
 post.position.set(x,1.05,-7.55); post.castShadow=true; scene.add(post);
}

// Original low-poly caveman models made from simple shapes.
const skinMats=[mat(0xc98b55),mat(0xb97749),mat(0xd7a06c),mat(0xa96740)];
const hairMats=[mat(0x39271e),mat(0x513522),mat(0x2e2925)];
const clothMats=[mat(0x537b37),mat(0x8a6338),mat(0x687a43)];
const white=mat(0xfff4d9), pupil=mat(0x241b16), mouth=mat(0x5a2c20);
const cavemen=[];
function part(parent,geo,material,pos,scale,rot){
 const mesh=new THREE.Mesh(geo,material);
 mesh.position.set(...pos);
 if(scale)mesh.scale.set(...scale);
 if(rot)mesh.rotation.set(...rot);
 mesh.castShadow=true; mesh.receiveShadow=true; parent.add(mesh); return mesh;
}
function addCaveman(index){
 const root=new THREE.Group();
 const skin=skinMats[index%skinMats.length], hair=hairMats[index%hairMats.length];
 const cloth=clothMats[index%clothMats.length];
 part(root,new THREE.CapsuleGeometry(.14,.17,3,7),skin,[0,.29,0]);
 part(root,new THREE.SphereGeometry(.175,10,8),skin,[0,.58,-.015],[1,1,.94]);
 part(root,new THREE.SphereGeometry(.18,9,7),hair,[0,.69,.015],[1,.55,1.05]);
 for(let t=0;t<3;t++)part(root,new THREE.SphereGeometry(.065,7,6),hair,[(t-1)*.105,.77,.015]);
 for(const side of [-1,1]){
  part(root,new THREE.SphereGeometry(.035,8,6),white,[side*.064,.605,-.164]);
  part(root,new THREE.SphereGeometry(.018,7,6),pupil,[side*.064,.604,-.195]);
  const arm=part(root,new THREE.CapsuleGeometry(.045,.16,3,6),skin,[side*.205,.32,-.005]);
  arm.rotation.z=side*-.48;
  const leg=part(root,new THREE.CapsuleGeometry(.045,.12,3,6),skin,[side*.09,.105,0]);
  leg.rotation.z=side*.08;
 }
 part(root,new THREE.SphereGeometry(.04,8,6),skin,[0,.56,-.19],[.8,1,1]);
 part(root,new THREE.SphereGeometry(.045,8,6),mouth,[0,.505,-.17],[1,.36,.5]);
 part(root,new THREE.CylinderGeometry(.14,.19,.17,7),cloth,[0,.19,0]);
 part(root,new THREE.TorusGeometry(.145,.018,5,12),bark,[0,.245,0]);
 part(root,new THREE.ConeGeometry(.095,.23,5),cloth,[0,.13,-.15],[1,1,1],[Math.PI/2,0,0]);
 root.scale.setScalar(.82+Math.random()*.22);
 const a=Math.random()*Math.PI*2,r=2.25+Math.random()*2.5;
 const home=new THREE.Vector3(Math.cos(a)*r,0,-1.4+Math.sin(a)*r);
 root.position.copy(home); root.rotation.y=Math.random()*Math.PI*2; scene.add(root);
 cavemen.push({root,home,velocity:new THREE.Vector3(),cooldown:0,stun:0,nextWander:Math.random()*3,wander:new THREE.Vector3()});
}
for(let i=0;i<12;i++)addCaveman(i);

let score=0;
function addScore(){
 score++; document.getElementById('count').textContent=score;
 drawSign(score); signTexture.needsUpdate=true;
}
let audio=null;
function playBoing(){
 try{
  if(!audio)audio=new (window.AudioContext||window.webkitAudioContext)();
  if(audio.state==='suspended')audio.resume();
  const osc=audio.createOscillator(),gain=audio.createGain();
  osc.type='sine'; osc.frequency.setValueAtTime(390,audio.currentTime);
  osc.frequency.exponentialRampToValueAtTime(175,audio.currentTime+.13);
  gain.gain.setValueAtTime(.12,audio.currentTime);
  gain.gain.exponentialRampToValueAtTime(.001,audio.currentTime+.15);
  osc.connect(gain); gain.connect(audio.destination); osc.start(); osc.stop(audio.currentTime+.16);
 }catch(e){}
}
function bop(dude,from,force){
 const dir=dude.root.position.clone().add(new THREE.Vector3(0,.28,0)).sub(from);
 dir.y=Math.max(.15,dir.y);
 if(dir.lengthSq()<.0001)dir.set(Math.random()-.5,.4,Math.random()-.5);
 dir.normalize();
 const power=THREE.MathUtils.clamp(force,1.2,4.1);
 dude.velocity.addScaledVector(dir,power);
 dude.velocity.y+=.8+power*.18;
 dude.stun=.75; dude.cooldown=.55;
 addScore(); playBoing();
}
function tryBop(handPos,handVelocity){
 const speed=handVelocity.length();
 if(speed<1.0)return;
 for(const dude of cavemen){
  if(dude.cooldown>0)continue;
  const target=dude.root.position.clone().add(new THREE.Vector3(0,.36,0));
  if(target.distanceTo(handPos)<.57)bop(dude,handPos,Math.min(4.1,speed*.8));
 }
}

// Rounded oversized fists follow the Quest controller grip poses.
function createFist(){
 const hand=new THREE.Group();
 const fistSkin=mat(0xe0ad7b,.72),knuckle=mat(0xf0c18c,.72);
 part(hand,new THREE.SphereGeometry(.225,12,10),fistSkin,[0,0,-.045],[1.05,.82,1.15]);
 for(let i=0;i<4;i++){
  const x=(i-1.5)*.087;
  part(hand,new THREE.SphereGeometry(.067,9,7),knuckle,[x,.055,-.205],[.88,.9,1]);
  const curl=part(hand,new THREE.CapsuleGeometry(.038,.085,3,6),fistSkin,[x,-.018,-.155]);
  curl.rotation.x=Math.PI/2;
 }
 const thumb=part(hand,new THREE.CapsuleGeometry(.055,.13,3,7),fistSkin,[-.205,-.015,-.02]);
 thumb.rotation.z=-.8;
 const wrist=part(hand,new THREE.CapsuleGeometry(.09,.18,3,7),fistSkin,[0,-.01,.16]);
 wrist.rotation.x=Math.PI/2;
 hand.position.set(0,-.02,-.04);
 return hand;
}
const controllers=[];
for(let i=0;i<2;i++){
 const grip=renderer.xr.getControllerGrip(i);
 const input=renderer.xr.getController(i);
 rig.add(grip); rig.add(input);
 grip.add(createFist());
 const item={grip,input,source:null,previous:new THREE.Vector3(),hasPrevious:false};
 input.addEventListener('connected',e=>{item.source=e.data;item.hasPrevious=false;});
 input.addEventListener('disconnected',()=>{item.source=null;item.hasPrevious=false;});
 controllers.push(item);
}
const vrButton=VRButton.createButton(renderer);
vrButton.style.position='fixed'; vrButton.style.bottom='14px';
vrButton.style.left='50%'; vrButton.style.transform='translateX(-50%)';
document.body.appendChild(vrButton);

let started=false;
document.getElementById('start').addEventListener('click',()=>{
 started=true; document.getElementById('intro').style.display='none';
 if(audio&&audio.state==='suspended')audio.resume();
});
const keys={};
addEventListener('keydown',e=>keys[e.code]=true);
addEventListener('keyup',e=>keys[e.code]=false);
let yaw=0,pitch=0,dragging=false,lastX=0,lastY=0;
renderer.domElement.addEventListener('pointerdown',e=>{
 if(renderer.xr.isPresenting)return;
 dragging=true; lastX=e.clientX; lastY=e.clientY;
 if(started&&e.button===0)desktopBop();
});
addEventListener('pointerup',()=>dragging=false);
addEventListener('pointermove',e=>{
 if(!dragging||renderer.xr.isPresenting)return;
 yaw-=(e.clientX-lastX)*.004; pitch-=(e.clientY-lastY)*.004;
 pitch=THREE.MathUtils.clamp(pitch,-1.15,1.15);
 camera.rotation.set(pitch,yaw,0,'YXZ'); lastX=e.clientX; lastY=e.clientY;
});
function desktopBop(){
 const origin=new THREE.Vector3(); camera.getWorldPosition(origin);
 const forward=new THREE.Vector3(); camera.getWorldDirection(forward);
 let best=null,bestD=Infinity;
 for(const dude of cavemen){
  const target=dude.root.position.clone().add(new THREE.Vector3(0,.3,0));
  const delta=target.sub(origin),along=delta.dot(forward);
  if(along<0||along>5)continue;
  const sideways=delta.addScaledVector(forward,-along).length();
  if(sideways<.75&&along<bestD){best=dude;bestD=along;}
 }
 if(best&&best.cooldown<=0)bop(best,best.root.position.clone().add(new THREE.Vector3(0,.35,1)),2.8);
}

const clock=new THREE.Clock(),handWorld=new THREE.Vector3(),temp=new THREE.Vector3();
renderer.setAnimationLoop(()=>{
 const dt=Math.min(clock.getDelta(),.04);
 if(started&&!renderer.xr.isPresenting){
  const forward=new THREE.Vector3(-Math.sin(yaw),0,-Math.cos(yaw));
  const right=new THREE.Vector3(Math.cos(yaw),0,-Math.sin(yaw));
  const move=new THREE.Vector3();
  if(keys.KeyW||keys.ArrowUp)move.add(forward);
  if(keys.KeyS||keys.ArrowDown)move.sub(forward);
  if(keys.KeyD||keys.ArrowRight)move.add(right);
  if(keys.KeyA||keys.ArrowLeft)move.sub(right);
  if(move.lengthSq())rig.position.addScaledVector(move.normalize(),4*dt);
 }
 if(started&&renderer.xr.isPresenting){
  rig.updateMatrixWorld(true);
  for(const item of controllers){
   item.grip.getWorldPosition(handWorld);
   if(item.hasPrevious){
    const velocity=handWorld.clone().sub(item.previous).divideScalar(Math.max(dt,.001));
    tryBop(handWorld,velocity);
   }
   item.previous.copy(handWorld); item.hasPrevious=true;
  }
 }
 for(const dude of cavemen){
  const root=dude.root;
  dude.cooldown=Math.max(0,dude.cooldown-dt);
  if(dude.stun>0)dude.stun-=dt;
  if(dude.stun<=0&&dude.velocity.lengthSq()<.04){
   dude.nextWander-=dt;
   if(dude.nextWander<=0){
    dude.nextWander=1.4+Math.random()*2.5;
    dude.wander.set(dude.home.x+(Math.random()-.5)*2.4,0,dude.home.z+(Math.random()-.5)*2.4);
   }
   temp.copy(dude.wander).sub(root.position); temp.y=0;
   if(temp.length()>.12){
    temp.normalize(); root.position.addScaledVector(temp,dt*.34);
    root.rotation.y=Math.atan2(temp.x,temp.z);
   }
  }
  if(dude.velocity.lengthSq()>.0005){
   root.position.addScaledVector(dude.velocity,dt);
   dude.velocity.y-=8.5*dt;
   const damping=Math.exp(-2.8*dt);
   dude.velocity.x*=damping; dude.velocity.z*=damping;
   root.rotation.z=THREE.MathUtils.damp(root.rotation.z,-dude.velocity.x*.12,5,dt);
   root.rotation.x=THREE.MathUtils.damp(root.rotation.x,dude.velocity.z*.1,5,dt);
   if(root.position.y<=0){
    root.position.y=0;
    if(dude.velocity.y<-.8)dude.velocity.y=-dude.velocity.y*.2;
    else dude.velocity.y=0;
    dude.velocity.x*=.72; dude.velocity.z*=.72;
    root.rotation.x=THREE.MathUtils.damp(root.rotation.x,0,5,dt);
    root.rotation.z=THREE.MathUtils.damp(root.rotation.z,0,5,dt);
   }
  }else{
   root.position.y=0;
   root.rotation.x=THREE.MathUtils.damp(root.rotation.x,0,4,dt);
   root.rotation.z=THREE.MathUtils.damp(root.rotation.z,0,4,dt);
  }
  const distance=Math.hypot(root.position.x,root.position.z+1.4);
  if(distance>10){
   root.position.copy(dude.home); dude.velocity.set(0,0,0); dude.stun=0;
   root.rotation.set(0,Math.random()*Math.PI*2,0);
  }
 }
 renderer.render(scene,camera);
});
addEventListener('resize',()=>{
 camera.aspect=innerWidth/innerHeight; camera.updateProjectionMatrix();
 renderer.setSize(innerWidth,innerHeight);
});
