[index.html](https://github.com/user-attachments/files/36639694/index.html)<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no" />
  <meta name="theme-color" content="#071322" />
  <title>QUIDDITCH VR — Flight League 3.0</title>
  <style>
    :root { color-scheme: dark; font-family: Inter, ui-sans-serif, system-ui, -apple-system, Segoe UI, sans-serif; }
    * { box-sizing: border-box; }
    html, body { width:100%; height:100%; margin:0; overflow:hidden; background:#071322; color:#f5f7fb; }
    canvas { display:block; width:100%; height:100%; }
    #menu {
      position:fixed; inset:0; z-index:5; display:grid; place-items:center;
      padding:24px; background:radial-gradient(ellipse at 50% 35%,rgba(22,67,92,.42),rgba(4,11,22,.95) 68%);
    }
    .panel { width:min(680px, 94vw); border:1px solid rgba(164,207,229,.22); border-radius:24px; padding:clamp(22px,4vw,42px);
      background:linear-gradient(145deg,rgba(13,31,49,.95),rgba(5,15,28,.96)); box-shadow:0 28px 90px rgba(0,0,0,.5); }
    .eyebrow { color:#82d8e8; letter-spacing:.24em; font-weight:800; font-size:11px; text-transform:uppercase; }
    h1 { margin:8px 0 0; font-size:clamp(42px,8vw,76px); line-height:.95; letter-spacing:-.06em; }
    h1 span { color:#f3c86b; }
    .subtitle { color:#b8c8d7; max-width:540px; line-height:1.55; margin:16px 0 24px; }
    .buttons { display:flex; flex-wrap:wrap; gap:12px; align-items:center; }
    button { font:inherit; border:0; border-radius:13px; padding:13px 18px; font-weight:800; cursor:pointer; color:#091522; background:#f3c86b; }
    button.secondary { color:#e7f2fa; background:#1b3449; border:1px solid #426078; }
    button:disabled { opacity:.5; cursor:not-allowed; }
    #vrSlot { display:none; }
    #vrLaunchButton { position:fixed !important; z-index:15 !important; right:20px !important; bottom:20px !important; left:auto !important; top:auto !important; border:0 !important; border-radius:13px !important; padding:14px 20px !important; color:#091522 !important; background:#86d9e7 !important; font-weight:900 !important; font-size:14px !important; box-shadow:0 10px 35px rgba(0,0,0,.4) !important; }
    #exitButton, #skipCutscene { position:absolute; top:16px; z-index:4; pointer-events:auto; padding:10px 13px; font-size:11px; letter-spacing:.06em; }
    #exitButton { left:16px; display:none; }
    #skipCutscene { right:16px; display:none; color:#071322; background:#86d9e7; }
    #message span { line-height:1.35; }
    .details { display:grid; grid-template-columns:repeat(3,1fr); gap:10px; margin-top:25px; }
    #careerSummary { margin-top:16px; padding:12px 14px; border-radius:12px; background:rgba(243,200,107,.08); border:1px solid rgba(243,200,107,.2); color:#d5e0e9; font-size:13px; line-height:1.55; }
    .detail { border:1px solid rgba(164,207,229,.14); background:rgba(255,255,255,.035); border-radius:13px; padding:12px; }
    .detail b { display:block; color:#f3c86b; font-size:13px; margin-bottom:5px; }
    .detail small { display:block; color:#aabaca; line-height:1.35; }
    #hud { position:fixed; z-index:3; inset:0; pointer-events:none; display:none; }
    .topbar { position:absolute; top:16px; left:16px; right:16px; display:flex; align-items:flex-start; justify-content:space-between; gap:10px; }
    .hudbox { border:1px solid rgba(189,220,238,.22); border-radius:13px; padding:10px 14px; background:rgba(4,14,25,.62); backdrop-filter:blur(8px); min-width:100px; }
    .hudlabel { color:#9fb4c5; font-size:10px; font-weight:800; letter-spacing:.16em; text-transform:uppercase; }
    .hudvalue { color:#fff; font-size:22px; font-weight:900; margin-top:2px; font-variant-numeric:tabular-nums; }
    #message { position:absolute; left:50%; bottom:7%; transform:translateX(-50%); text-align:center; width:min(90vw,620px); color:#f7fbff; font-weight:800; text-shadow:0 2px 12px #000; }
    #message span { display:inline-block; padding:9px 14px; border-radius:12px; background:rgba(4,14,25,.58); border:1px solid rgba(189,220,238,.18); }
    #crosshair { position:absolute; left:50%; top:50%; width:12px; height:12px; transform:translate(-50%,-50%); border:1px solid rgba(255,255,255,.8); border-radius:50%; opacity:.55; }
    #result { position:fixed; inset:0; display:none; z-index:6; place-items:center; background:rgba(3,10,19,.78); padding:22px; }
    #result .panel { max-width:460px; text-align:center; }
    #result h2 { font-size:38px; margin:7px 0; }
    #resultScore { font-size:54px; font-weight:950; color:#f3c86b; margin:8px; }
    #footerHint { position:fixed; z-index:4; bottom:12px; right:16px; color:rgba(230,242,250,.7); font-size:11px; pointer-events:none; }
    @media (max-width:560px) { .details { grid-template-columns:1fr; } .detail { display:flex; justify-content:space-between; gap:12px; } .detail small { text-align:right; } .topbar { top:8px; left:8px; right:8px; } .hudbox { min-width:0; padding:8px 10px; } .hudvalue { font-size:17px; } }
  </style>
  <script type="importmap">
    { "imports": {
      "three": "https://cdn.jsdelivr.net/npm/three@0.186.0/build/three.module.js",
      "three/addons/": "https://cdn.jsdelivr.net/npm/three@0.186.0/examples/jsm/"
    } }
  </script>
</head>
<body>
  <div id="menu">
    <div class="panel">
      <div class="eyebrow">Flight League 3.0 · single-player adventure</div>
      <h1>QUIDDITCH <span>VR</span></h1>
      <p class="subtitle">A single-player broom-sport adventure. Compete in full matches, explore the grounds beyond the stadium, discover flight challenges and build your career.</p>
      <div class="buttons">
        <button id="desktopStart">PLAY EXHIBITION MATCH</button>
        <button id="careerStart" class="secondary">START CAREER SEASON</button>
        <button class="secondary" id="exploreStart">EXPLORE THE GROUNDS</button>
        <div id="vrSlot"></div>
        <button class="secondary" id="howButton">HOW TO PLAY</button>
      </div>
      <div class="details">
        <div class="detail"><b>FLIGHT</b><small>Inertial movement, steering, dive and boost</small></div>
        <div class="detail"><b>7 VS 7 AI TEAMS</b><small>Chasers, Keepers, Beaters and Seekers</small></div>
        <div class="detail"><b>FULL MATCH</b><small>Passing, keeper saves, Bludgers and career progress</small></div>
        <div class="detail"><b>OPEN GROUNDS</b><small>Fly beyond the pitch to the castle, lake, forest and training course</small></div>
        <div class="detail"><b>STORY MOMENTS</b><small>Career intro scenes, announcer dialogue and match-day presentation</small></div>
      </div>
      <div id="careerSummary">Career record loading…</div>
      <p id="howText" style="display:none;color:#b8c8d7;line-height:1.55;margin:20px 0 0">
        <b style="color:#fff">Quest 2:</b> left thumbstick = accelerate / brake and steer; right thumbstick = pitch and bank; either controller trigger = pick up or throw the Quaffle, or catch the Snitch when close; hold a face button to boost.<br><br>
        <b style="color:#fff">Computer:</b> W/S = accelerate / brake; A/D = turn; arrow keys = pitch / bank; Shift = boost; E = pick up / throw; Q = pass; F = swing at a nearby Bludger; M / Escape = return from free flight; move the mouse to look around (click the scene first).<br><br>
        Blue team attacks the far hoops; red team attacks the near hoops. Goals are worth 10 points. A Snitch catch is worth 150 and ends the match. AI players pass, shoot, defend and seek the Snitch. In Explore mode, fly outside the stadium, find four landmarks and pass through glowing flight rings to earn career XP.
      </p>
    </div>
  </div>

  <div id="hud">
    <div class="topbar">
      <div class="hudbox"><div class="hudlabel">BLUE — RED</div><div class="hudvalue" id="scoreHud">0 — 0</div></div>
      <div class="hudbox"><div class="hudlabel">MATCH TIME</div><div class="hudvalue" id="timeHud">3:00</div></div>
      <div class="hudbox"><div class="hudlabel">BROOM SPEED</div><div class="hudvalue" id="speedHud">0 km/h</div></div>
      <div class="hudbox"><div class="hudlabel">FLIGHT ENERGY</div><div class="hudvalue" id="altHud">100%</div></div>
    </div>
    <div id="crosshair"></div>
    <button id="exitButton" class="secondary">RETURN TO MENU</button>
    <button id="skipCutscene" class="secondary">SKIP SCENE ▸</button>
    <div id="message"><span>Find your teammates. Trigger: pick up / throw · A or Q: pass · avoid Bludgers.</span></div>
  </div>
  <div id="result">
    <div class="panel">
      <div class="eyebrow">Flight League · final whistle</div>
      <h2 id="resultTitle">MATCH COMPLETE</h2>
      <div id="resultScore">0 — 0</div>
      <p id="resultLine" class="subtitle" style="margin:0 auto 22px">Great flying.</p>
      <p id="careerLine" style="color:#f3c86b;font-weight:800;margin:0 0 20px"></p>
      <button id="againButton">PLAY AGAIN</button>
      <button id="menuButton" class="secondary" style="margin-left:8px">MAIN MENU</button>
    </div>
  </div>
  <div id="footerHint">Single-player fan project · WebXR build 0.3 · no official affiliation</div>

  <script type="module">
    import * as THREE from 'three';
    import { VRButton } from 'three/addons/webxr/VRButton.js';

    const $ = (id) => document.getElementById(id);
    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0x87b8d5);
    scene.fog = new THREE.Fog(0x9bc4d8, 240, 1250);

    const camera = new THREE.PerspectiveCamera(76, window.innerWidth / window.innerHeight, 0.08, 420);
    camera.position.set(0, 1.6, 0);
    camera.rotation.order = 'YXZ';
    const playerRig = new THREE.Group();
    playerRig.position.set(0, 7.5, 34);
    scene.add(playerRig);
    playerRig.add(camera);

    const renderer = new THREE.WebGLRenderer({ antialias: true, powerPreference: 'high-performance' });
    renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 1.35));
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.xr.enabled = true;
    renderer.outputColorSpace = THREE.SRGBColorSpace;
    renderer.toneMapping = THREE.ACESFilmicToneMapping;
    renderer.toneMappingExposure = 1.12;
    document.body.appendChild(renderer.domElement);
    const vrLaunchButton = VRButton.createButton(renderer, { optionalFeatures: ['local-floor', 'bounded-floor'] });
    vrLaunchButton.id = 'vrLaunchButton';
    document.body.appendChild(vrLaunchButton);

    const hemi = new THREE.HemisphereLight(0xd9efff, 0x4b6242, 1.45);
    scene.add(hemi);
    const sun = new THREE.DirectionalLight(0xffedc8, 2.2);
    sun.position.set(-45, 80, 25);
    scene.add(sun);

    const mat = (color, roughness=0.8, metalness=0) => new THREE.MeshStandardMaterial({ color, roughness, metalness });
    const grassMat = mat(0x3f7948);
    const stripeMatA = mat(0x4b8950);
    const stripeMatB = mat(0x427e49);
    const whiteMat = mat(0xe8f0e2, 0.7);
    const goldMat = mat(0xeabf51, 0.34, 0.65);
    const darkMat = mat(0x1b2832, 0.65, 0.15);
    const woodMat = mat(0x6a3f25, 0.52);
    const redMat = mat(0x9c3442, 0.65);
    const blueMat = mat(0x2d607e, 0.65);

    function addBox(parent, w, h, d, material, pos, rotY=0) {
      const mesh = new THREE.Mesh(new THREE.BoxGeometry(w,h,d), material);
      mesh.position.set(...pos); mesh.rotation.y = rotY; parent.add(mesh); return mesh;
    }
    function cylinderBetween(parent, a, b, radius, material, radial=10) {
      const dir = new THREE.Vector3().subVectors(b,a);
      const mesh = new THREE.Mesh(new THREE.CylinderGeometry(radius, radius, dir.length(), radial), material);
      mesh.position.copy(a).add(b).multiplyScalar(0.5);
      mesh.quaternion.setFromUnitVectors(new THREE.Vector3(0,1,0), dir.normalize());
      parent.add(mesh); return mesh;
    }

    // Terrain and pitch. The playable world extends well beyond the stadium.
    const grassCanvas = document.createElement('canvas'); grassCanvas.width = 512; grassCanvas.height = 512;
    const grassCtx = grassCanvas.getContext('2d'); grassCtx.fillStyle = '#527b43'; grassCtx.fillRect(0,0,512,512);
    let grassSeed = 91473; const grassRand = () => { grassSeed = (grassSeed * 1664525 + 1013904223) >>> 0; return grassSeed / 4294967296; };
    for (let i=0;i<18000;i++) { const v = Math.floor(52 + grassRand()*55); grassCtx.fillStyle = `rgba(${35+Math.floor(grassRand()*24)},${v},${28+Math.floor(grassRand()*20)},${0.12+grassRand()*0.22})`; grassCtx.fillRect(grassRand()*512,grassRand()*512,1+grassRand()*3,1+grassRand()*2); }
    const grassTexture = new THREE.CanvasTexture(grassCanvas); grassTexture.colorSpace = THREE.SRGBColorSpace;
    grassTexture.wrapS = grassTexture.wrapT = THREE.RepeatWrapping; grassTexture.repeat.set(48,54); grassTexture.anisotropy = Math.min(4,renderer.capabilities.getMaxAnisotropy());
    const worldGrassMat = new THREE.MeshStandardMaterial({map:grassTexture, color:0xc2d0b1, roughness:1});
    const ground = new THREE.Mesh(new THREE.PlaneGeometry(1700,1900), worldGrassMat);
    ground.rotation.x = -Math.PI/2; ground.position.y = -0.18; ground.receiveShadow = true; scene.add(ground);

    // Distant hills and a forest belt create a world to fly through outside the arena.
    const hillMat = mat(0x526d54,1), farHillMat = mat(0x718b8a,1), treeTrunkMat = mat(0x4b3426,0.95), treeLeafMat = mat(0x244b35,0.98);
    const hillGeo = new THREE.SphereGeometry(1,20,14);
    for (let i=0;i<34;i++) {
      const a=i/34*Math.PI*2, r=460+(i%5)*65, h=60+(i%6)*16;
      const hill=new THREE.Mesh(hillGeo,i%3===0?farHillMat:hillMat);
      hill.position.set(Math.cos(a)*r,-18+h*0.16,Math.sin(a)*r);
      hill.scale.set(105+(i%4)*22,h,125+(i%5)*20); scene.add(hill);
    }
    const treeCount=310, trunkGeo=new THREE.CylinderGeometry(0.42,0.62,5.2,7), leafGeo=new THREE.ConeGeometry(4.2,13,8);
    const treeTrunks=new THREE.InstancedMesh(trunkGeo,treeTrunkMat,treeCount), treeCanopies=new THREE.InstancedMesh(leafGeo,treeLeafMat,treeCount);
    const treeDummy=new THREE.Object3D(); let placedTrees=0; let worldSeed=7731;
    const worldRand=()=>{worldSeed=(worldSeed*1103515245+12345)>>>0;return worldSeed/4294967296;};
    while(placedTrees<treeCount){
      const x=(worldRand()-0.5)*1040,z=(worldRand()-0.5)*1120;
      if(Math.hypot(x,z)<132 || (x>115&&x<315&&z>-245&&z<5) || (x>-330&&x<-120&&z>-310&&z<-105)) continue;
      const h=0.82+worldRand()*0.55, n=placedTrees;
      treeDummy.position.set(x,2.4,z);treeDummy.rotation.set(0,worldRand()*Math.PI*2,0);treeDummy.scale.set(h,h,h);treeDummy.updateMatrix();treeTrunks.setMatrixAt(n,treeDummy.matrix);
      treeDummy.position.set(x,8.0*h,z);treeDummy.scale.set(h,h,h);treeDummy.updateMatrix();treeCanopies.setMatrixAt(n,treeDummy.matrix);
      const tint=new THREE.Color().setHSL(0.29+worldRand()*0.06,0.35,0.20+worldRand()*0.12);treeCanopies.setColorAt(n,tint);placedTrees++;
    }
    scene.add(treeTrunks,treeCanopies);

    // Landmark paths, lake, castle courtyard, forest lodge and a flight-training course.
    const pathMat=mat(0x81765f,0.95), stoneMat=mat(0x737d80,0.88), roofMat=mat(0x3e4c59,0.82), waterMat=new THREE.MeshPhysicalMaterial({color:0x286a83,metalness:0.35,roughness:0.18,clearcoat:0.9,clearcoatRoughness:0.12});
    function makePath(x,z,w,d,rotation=0){const path=new THREE.Mesh(new THREE.PlaneGeometry(w,d),pathMat);path.rotation.x=-Math.PI/2;path.rotation.z=rotation;path.position.set(x,0.015,z);scene.add(path);return path;}
    makePath(90,-85,12,255,-0.28); makePath(165,-155,12,200,0.52); makePath(-110,70,10,250,-0.34); makePath(40,190,10,210,0.16);
    const lake=new THREE.Mesh(new THREE.CircleGeometry(1,72),waterMat);lake.rotation.x=-Math.PI/2;lake.position.set(-235,0.035,-220);lake.scale.set(94,1,69);scene.add(lake);
    const lakeRim=new THREE.Mesh(new THREE.TorusGeometry(1,0.018,6,96),mat(0xb9c7a2,0.9));lakeRim.rotation.x=Math.PI/2;lakeRim.position.set(-235,0.08,-220);lakeRim.scale.set(97,69,1);scene.add(lakeRim);
    // Castle courtyard: stone keep, four towers, parapets, roofs and pennants.
    function buildTower(x,z,height=27){
      const shaft=new THREE.Mesh(new THREE.CylinderGeometry(5.2,6.1,height,12),stoneMat);shaft.position.set(x,height/2,z);scene.add(shaft);
      const cap=new THREE.Mesh(new THREE.ConeGeometry(6.6,10,12),roofMat);cap.position.set(x,height+5,z);scene.add(cap);
      const belt=new THREE.Mesh(new THREE.TorusGeometry(5.45,0.28,6,18),goldMat);belt.position.set(x,height-1,z);scene.add(belt);
      for(let k=0;k<4;k++){const a=k*Math.PI/2;const slit=addBox(scene,0.55,3.8,0.35,darkMat,[x+Math.cos(a)*5.05,height*0.62,z+Math.sin(a)*5.05],-a);}
    }
    const castleX=220,castleZ=-160;
    addBox(scene,66,21,48,stoneMat,[castleX,10.5,castleZ]);
    addBox(scene,78,3,59,stoneMat,[castleX,22,castleZ]);
    addBox(scene,40,28,34,mat(0x56666c,0.9),[castleX,14,castleZ+1]);
    for(const [dx,dz] of [[-39,-30],[39,-30],[-39,30],[39,30]])buildTower(castleX+dx,castleZ+dz,27+(dx>0?5:0));
    for(let i=0;i<7;i++){const win=addBox(scene,2.4,5,0.5,darkMat,[castleX-24+i*8,13,castleZ-24]);}
    for(let i=0;i<8;i++){const merlon=addBox(scene,3.2,3.4,3.2,stoneMat,[castleX-32+i*9,25,castleZ-28]);}
    const lodgeX=-220,lodgeZ=175;
    addBox(scene,24,12,19,woodMat,[lodgeX,6,lodgeZ]);
    const lodgeRoof=new THREE.Mesh(new THREE.ConeGeometry(18,10,4),roofMat);lodgeRoof.position.set(lodgeX,17,lodgeZ);lodgeRoof.rotation.y=Math.PI/4;scene.add(lodgeRoof);
    addBox(scene,4,7,0.4,darkMat,[lodgeX,3.7,lodgeZ-9.7]);
    // Village cottages to give the far side of the map scale and places to fly past.
    for(let i=0;i<7;i++){const x=310+(i%3)*27,z=110+Math.floor(i/3)*36;addBox(scene,17,9,15,mat(i%2?0x9a8b73:0x887b6b,0.9),[x,4.5,z]);const roof=new THREE.Mesh(new THREE.ConeGeometry(13,8,4),i%2?roofMat:redMat);roof.position.set(x,13,z);roof.rotation.y=Math.PI/4;scene.add(roof);addBox(scene,3.2,5,0.3,darkMat,[x,2.6,z-7.7]);}
    // Training hoops outside the stadium act as discoverable skill checkpoints.
    const exploreRings=[],locationMarkers=[
      {name:'CASTLE COURTYARD',position:new THREE.Vector3(castleX,8,castleZ),radius:42},
      {name:'MOONWATER LAKE',position:new THREE.Vector3(-235,8,-220),radius:62},
      {name:'WHISPERING FOREST LODGE',position:new THREE.Vector3(lodgeX,8,lodgeZ),radius:48},
      {name:'FLIGHT TRAINING COURSE',position:new THREE.Vector3(165,12,245),radius:55}
    ];
    function makeWorldLabel(text,position){
      const canvas=document.createElement('canvas');canvas.width=768;canvas.height=144;const ctx=canvas.getContext('2d');
      ctx.fillStyle='rgba(5,17,28,0.82)';ctx.beginPath();ctx.roundRect(12,12,744,120,22);ctx.fill();ctx.strokeStyle='rgba(241,204,120,0.9)';ctx.lineWidth=5;ctx.stroke();
      ctx.fillStyle='#fff4d6';ctx.font='800 44px system-ui, sans-serif';ctx.textAlign='center';ctx.textBaseline='middle';ctx.fillText(text,384,74);
      const texture=new THREE.CanvasTexture(canvas);texture.colorSpace=THREE.SRGBColorSpace;const sprite=new THREE.Sprite(new THREE.SpriteMaterial({map:texture,transparent:true,depthWrite:false}));
      sprite.position.copy(position);sprite.position.y+=28;sprite.scale.set(27,5.1,1);scene.add(sprite);
    }
    locationMarkers.forEach(loc=>makeWorldLabel(loc.name,loc.position));
    const ringGlowMat=new THREE.MeshStandardMaterial({color:0xf4cc78,emissive:0x9c6a1e,emissiveIntensity:1.1,metalness:0.35,roughness:0.28});
    const ringPoints=[[0,17,155],[85,26,245],[185,30,225],[300,22,40],[-235,24,-220],[-220,24,175],[130,36,-95]];
    ringPoints.forEach((v,i)=>{const ring=new THREE.Mesh(new THREE.TorusGeometry(5.2,0.25,10,42),ringGlowMat);ring.position.set(...v);ring.rotation.y=(i%2)*0.45;scene.add(ring);const orb=new THREE.PointLight(0xffc86a,0.65,13);orb.position.copy(ring.position);scene.add(orb);exploreRings.push({mesh:ring,position:ring.position.clone(),found:false,light:orb});});
    const field = new THREE.Mesh(new THREE.PlaneGeometry(46,108), stripeMatA);
    field.rotation.x = -Math.PI/2; field.position.y = 0.03; scene.add(field);
    for (let i=0;i<9;i++) {
      const stripe = new THREE.Mesh(new THREE.PlaneGeometry(46,6), i%2 ? stripeMatA : stripeMatB);
      stripe.rotation.x = -Math.PI/2; stripe.position.set(0,0.045,-48+i*12); scene.add(stripe);
    }
    const lineY = 0.09;
    addBox(scene,0.22,0.04,108,whiteMat,[-23,lineY,0]);
    addBox(scene,0.22,0.04,108,whiteMat,[23,lineY,0]);
    addBox(scene,46,0.04,0.22,whiteMat,[0,lineY,-54]);
    addBox(scene,46,0.04,0.22,whiteMat,[0,lineY,54]);
    const centerCircle = new THREE.Mesh(new THREE.TorusGeometry(8,0.12,8,64), whiteMat);
    centerCircle.rotation.x = Math.PI/2; centerCircle.position.y = lineY+0.02; scene.add(centerCircle);
    const centerSpot = new THREE.Mesh(new THREE.CircleGeometry(0.34,24), whiteMat);
    centerSpot.rotation.x=-Math.PI/2; centerSpot.position.y=lineY+0.025; scene.add(centerSpot);
    // Professional pitch markings: halfway line, keeper zones and scoring-area arcs.
    addBox(scene,46,0.035,0.16,whiteMat,[0,lineY+0.015,0]);
    for (const z of [-43,43]) {
      const arc=new THREE.Mesh(new THREE.TorusGeometry(8,0.085,6,56,Math.PI),whiteMat);
      arc.rotation.x=Math.PI/2;arc.position.set(0,lineY+0.03,z);scene.add(arc);
      const keeperLine=new THREE.Mesh(new THREE.TorusGeometry(5.5,0.06,6,48,Math.PI),whiteMat);
      keeperLine.rotation.x=Math.PI/2;keeperLine.position.set(0,lineY+0.03,z);scene.add(keeperLine);
    }

    // Stadium bowl: terraced rows and thousands of instanced spectators/seats.
    const standBase = mat(0x344653,0.92);
    const standTrim = mat(0x637b86,0.85);
    for (let row=0; row<7; row++) {
      const radiusX = 53 + row*3.1;
      const radiusZ = 65 + row*3.6;
      const y = 4.5 + row*1.12;
      const count = 180;
      const seatGeo = new THREE.BoxGeometry(1.0,0.55,0.82);
      const seats = new THREE.InstancedMesh(seatGeo, standBase, count);
      const dummy = new THREE.Object3D();
      for (let i=0;i<count;i++) {
        const angle = i/count*Math.PI*2;
        dummy.position.set(Math.cos(angle)*radiusX,y,Math.sin(angle)*radiusZ);
        dummy.rotation.set(0,-angle,0);
        dummy.scale.set(1,1,1);
        dummy.updateMatrix(); seats.setMatrixAt(i,dummy.matrix);
        const c = new THREE.Color().setHSL((i%7===0?0.04:(i%5===0?0.57:0.11)),0.34,0.38 + (i%4)*0.035);
        seats.setColorAt(i,c);
      }
      scene.add(seats);
      const trim = new THREE.Mesh(new THREE.TorusGeometry(radiusX+0.4,0.18,6,180),standTrim);
      trim.position.y=y+0.45; trim.scale.set(1,1,radiusZ/radiusX); scene.add(trim);
    }
    // Instanced spectators give the stands a filled, match-day appearance at Quest-friendly draw cost.
    const crowdBodyGeo=new THREE.CapsuleGeometry(0.20,0.40,2,5);
    const crowdHeadGeo=new THREE.SphereGeometry(0.16,6,5);
    const crowdBodies=new THREE.InstancedMesh(crowdBodyGeo,mat(0x527087,0.9),1260);
    const crowdHeads=new THREE.InstancedMesh(crowdHeadGeo,mat(0xc69b78,0.9),1260);
    const crowdDummy=new THREE.Object3D();
    for(let row=0;row<7;row++)for(let i=0;i<180;i++){
      const angle=i/180*Math.PI*2,rx=53+row*3.1,rz=65+row*3.6,y=5.15+row*1.12;
      const x=Math.cos(angle)*rx,z=Math.sin(angle)*rz;
      crowdDummy.position.set(x,y,z);crowdDummy.rotation.set(0,-angle,0);crowdDummy.scale.set(1,1,1);crowdDummy.updateMatrix();
      const n=row*180+i;crowdBodies.setMatrixAt(n,crowdDummy.matrix);
      crowdBodies.setColorAt(n,new THREE.Color().setHSL((i%9)/9,0.42,0.35+(i%4)*0.07));
      crowdDummy.position.set(x,y+0.38,z);crowdDummy.scale.set(1,1,1);crowdDummy.updateMatrix();crowdHeads.setMatrixAt(n,crowdDummy.matrix);
    }
    crowdBodies.instanceMatrix.needsUpdate=true;crowdHeads.instanceMatrix.needsUpdate=true;
    if(crowdBodies.instanceColor)crowdBodies.instanceColor.needsUpdate=true;
    scene.add(crowdBodies,crowdHeads);

    const outerWall = new THREE.Mesh(new THREE.CylinderGeometry(82,76,15,96,1,true), mat(0x253d4e,0.85));
    outerWall.position.y=7; scene.add(outerWall);
    const upperRim = new THREE.Mesh(new THREE.TorusGeometry(82,0.7,8,120), goldMat);
    upperRim.position.y=14.5; upperRim.scale.set(1,1,1.12); scene.add(upperRim);

    // Stadium pillars and banners
    for (let i=0;i<16;i++) {
      const a=i/16*Math.PI*2, x=Math.cos(a)*76, z=Math.sin(a)*86;
      cylinderBetween(scene,new THREE.Vector3(x,10,z),new THREE.Vector3(x,23,z),0.38,standTrim,8);
      const banner = new THREE.Mesh(new THREE.PlaneGeometry(3.2,5.5), i%2?redMat:blueMat);
      banner.position.set(x,18.3,z); banner.rotation.y=-a; scene.add(banner);
      const stripe = new THREE.Mesh(new THREE.PlaneGeometry(0.35,5.3),goldMat);
      stripe.position.set(x,18.3,z+0.025); stripe.rotation.y=-a; scene.add(stripe);
    }

    // Goal towers: three vertical rings at each end of the pitch.
    const hoopCenters = [];
    for (const end of [-1,1]) {
      const z = end*57;
      for (const [i,x] of [-8,0,8].entries()) {
        const y = i===1 ? 15.3 : 9.2;
        cylinderBetween(scene,new THREE.Vector3(x,y*0.22,z+end*1.2),new THREE.Vector3(x,y,z+end*1.2),0.17,goldMat,10);
        const ring = new THREE.Mesh(new THREE.TorusGeometry(1.75,0.16,12,36),goldMat);
        ring.position.set(x,y,z); scene.add(ring);
        const inner = new THREE.Mesh(new THREE.TorusGeometry(1.48,0.035,6,36),whiteMat);
        inner.position.copy(ring.position); scene.add(inner);
        hoopCenters.push(new THREE.Vector3(x,y,z));
        const brace = new THREE.Mesh(new THREE.SphereGeometry(0.26,12,10),goldMat);
        brace.position.set(x,y,z+end*0.16); scene.add(brace);
      }
      const goalLine = new THREE.Mesh(new THREE.TorusGeometry(12,0.08,6,64),whiteMat);
      goalLine.rotation.x=Math.PI/2; goalLine.position.set(0,0.12,z-end*4); scene.add(goalLine);
    }

    // Goal support frames and subtle hanging net strands behind each set of hoops.
    for(const end of [-1,1]){
      const z=end*59.4;
      for(const x of [-8,0,8]){
        const y=x===0?15.3:9.2;
        cylinderBetween(scene,new THREE.Vector3(x-1.85,y,z),new THREE.Vector3(x-1.85,y-2.0,z+end*0.8),0.045,whiteMat,6);
        cylinderBetween(scene,new THREE.Vector3(x+1.85,y,z),new THREE.Vector3(x+1.85,y-2.0,z+end*0.8),0.045,whiteMat,6);
        cylinderBetween(scene,new THREE.Vector3(x-1.85,y-2,z+end*0.8),new THREE.Vector3(x+1.85,y-2,z+end*0.8),0.045,whiteMat,6);
      }
    }

    // Lamps around the arena
    for (let i=0;i<24;i++) {
      const a=i/24*Math.PI*2, x=Math.cos(a)*83, z=Math.sin(a)*96;
      const pole = new THREE.Mesh(new THREE.CylinderGeometry(0.13,0.18,10,8),darkMat);
      pole.position.set(x,19,z); scene.add(pole);
      const lamp = new THREE.Mesh(new THREE.SphereGeometry(0.8,12,10),new THREE.MeshBasicMaterial({color:0xffe6a0}));
      lamp.position.set(x,24,z); scene.add(lamp);
    }

    // Clouds
    const cloudMat = new THREE.MeshStandardMaterial({color:0xf0f6f7,roughness:1,transparent:true,opacity:0.86});
    const clouds=[];
    for(let i=0;i<17;i++) {
      const g=new THREE.Group();
      const baseX=(i%5)*47-94, baseY=42+(i%4)*7, baseZ=(Math.floor(i/5)-1)*68-25;
      for(let j=0;j<5;j++) {
        const puff=new THREE.Mesh(new THREE.SphereGeometry(3.4+(j%3)*1.1,10,8),cloudMat);
        puff.position.set((j-2)*3.1,(j%2)*1.0,Math.sin(j)*2.1); puff.scale.y=0.55; g.add(puff);
      }
      g.position.set(baseX,baseY,baseZ); scene.add(g); clouds.push(g);
    }

    // Animated crowd colour lights
    const lightDots = new THREE.Group();
    for(let i=0;i<70;i++) {
      const a=i/70*Math.PI*2;
      const dot=new THREE.Mesh(new THREE.SphereGeometry(0.28,7,6),new THREE.MeshBasicMaterial({color:i%3===0?0xf6cb67:(i%3===1?0x83dbe8:0xe9f3ff)}));
      dot.position.set(Math.cos(a)*62,11+Math.sin(i*2)*2.8,Math.sin(a)*77); lightDots.add(dot);
    }
    scene.add(lightDots);

    // Broom model attached to the player's view, visible in the lower part of the VR view.
    const broom = new THREE.Group();
    const handle = new THREE.Mesh(new THREE.CylinderGeometry(0.045,0.065,1.75,10),woodMat);
    handle.rotation.x=Math.PI/2; handle.position.set(0,-0.62,-1.05); broom.add(handle);
    const grip = new THREE.Mesh(new THREE.CylinderGeometry(0.09,0.09,0.42,10),darkMat);
    grip.rotation.x=Math.PI/2; grip.position.set(0,-0.62,-0.42); broom.add(grip);
    const bristleGroup=new THREE.Group(); bristleGroup.position.set(0,-0.62,0.04); broom.add(bristleGroup);
    for(let i=0;i<13;i++) {
      const bristle=new THREE.Mesh(new THREE.ConeGeometry(0.055,0.72,5),mat(i%2?0x95602e:0x754622));
      bristle.rotation.x=-Math.PI/2; bristle.rotation.z=(i-6)*0.075;
      bristle.position.set((i-6)*0.045,0,0.43); bristleGroup.add(bristle);
    }
    camera.add(broom);

    // In-headset HUD: HTML overlays are not automatically visible in immersive WebXR.
    const vrHudCanvas = document.createElement('canvas');
    vrHudCanvas.width = 1024; vrHudCanvas.height = 220;
    const vrHudCtx = vrHudCanvas.getContext('2d');
    const vrHudTexture = new THREE.CanvasTexture(vrHudCanvas);
    vrHudTexture.colorSpace = THREE.SRGBColorSpace;
    const vrHud = new THREE.Mesh(new THREE.PlaneGeometry(1.7,0.365), new THREE.MeshBasicMaterial({map:vrHudTexture,transparent:true,depthWrite:false}));
    vrHud.position.set(-0.88,0.93,-2.8); vrHud.renderOrder=12; camera.add(vrHud);
    const vrMessageCanvas = document.createElement('canvas');
    vrMessageCanvas.width=1024; vrMessageCanvas.height=128;
    const vrMessageCtx=vrMessageCanvas.getContext('2d');
    const vrMessageTexture=new THREE.CanvasTexture(vrMessageCanvas);
    vrMessageTexture.colorSpace=THREE.SRGBColorSpace;
    const vrMessage=new THREE.Mesh(new THREE.PlaneGeometry(1.65,0.205),new THREE.MeshBasicMaterial({map:vrMessageTexture,transparent:true,depthWrite:false}));
    vrMessage.position.set(0,-0.58,-2.75);vrMessage.renderOrder=13;camera.add(vrMessage);vrMessage.visible=false;

    // Quaffle
    const quaffle = new THREE.Mesh(new THREE.SphereGeometry(0.58,24,18),mat(0xb34b2b,0.5));
    const seam = new THREE.Mesh(new THREE.TorusGeometry(0.585,0.022,5,28),mat(0x351b14,0.8));
    seam.rotation.x=Math.PI/2; quaffle.add(seam); scene.add(quaffle);
    let quaffleVelocity=new THREE.Vector3();
    let quaffleHeld=false, quaffleCarrier=null;
    const previousBallPos=new THREE.Vector3();

    // Golden Snitch with animated wings
    const snitch=new THREE.Group();
    const snitchBall=new THREE.Mesh(new THREE.SphereGeometry(0.33,20,16),goldMat); snitch.add(snitchBall);
    const snitchGlow=new THREE.PointLight(0xffd75e,1.7,9); snitch.add(snitchGlow);
    const wings=[];
    for(const side of [-1,1]) {
      const wing=new THREE.Group();
      const feather=new THREE.Mesh(new THREE.SphereGeometry(0.5,12,8),new THREE.MeshStandardMaterial({color:0xffe7a0,metalness:0.3,roughness:0.3}));
      feather.scale.set(1.5,0.12,0.45); feather.position.x=side*0.72; feather.rotation.z=side*0.2; wing.add(feather);
      for(let j=0;j<3;j++) {
        const f=new THREE.Mesh(new THREE.ConeGeometry(0.13,0.7,6),goldMat);
        f.rotation.z=side*Math.PI/2; f.position.set(side*(1.15+j*0.18),0,(j-1)*0.22); wing.add(f);
      }
      wing.position.x=side*0.28; snitch.add(wing); wings.push(wing);
    }
    scene.add(snitch);

    // Other flyers add scale and movement to the arena (ambient, non-colliding).
    const flyers=[];
    function makeFlyer(index) {
      const g=new THREE.Group();
      const robe=new THREE.Mesh(new THREE.CapsuleGeometry(0.34,0.88,4,8),index%2?blueMat:redMat); robe.rotation.x=Math.PI/2; g.add(robe);
      const head=new THREE.Mesh(new THREE.SphereGeometry(0.24,10,8),mat(0xd3a47e)); head.position.set(0,0.42,-0.05); g.add(head);
      const broomStick=new THREE.Mesh(new THREE.CylinderGeometry(0.035,0.05,2.1,7),woodMat); broomStick.rotation.x=Math.PI/2; broomStick.position.set(0,-0.12,0.98); g.add(broomStick);
      const cape=new THREE.Mesh(new THREE.ConeGeometry(0.42,1.25,7),index%2?redMat:blueMat); cape.rotation.x=Math.PI/2; cape.position.set(0,-0.1,0.65); g.add(cape);
      scene.add(g); flyers.push({group:g,index});
    }
    for(let i=0;i<6;i++) makeFlyer(i);

    // Input state
    const keys=Object.create(null);
    let mouseLocked=false,passPressed=false,beaterPressed=false;
    window.addEventListener('keydown',e=>{keys[e.code]=true;if(['ArrowUp','ArrowDown','ArrowLeft','ArrowRight','Space'].includes(e.code))e.preventDefault(); if(e.code==='KeyE')doAction();if(e.code==='KeyQ'&&!e.repeat)passBall();if(e.code==='KeyF'&&!e.repeat)swingBatter();if((e.code==='Escape'||e.code==='KeyM')&&freeRoamActive)leaveToMenu();if(e.code==='Space'&&cutsceneActive)skipCareerCutscene();});
    window.addEventListener('keyup',e=>{keys[e.code]=false;});
    renderer.domElement.addEventListener('click',()=>{ if(!renderer.xr.isPresenting && document.pointerLockElement!==renderer.domElement && !freeRoamActive) renderer.domElement.requestPointerLock?.(); });
    document.addEventListener('pointerlockchange',()=>{mouseLocked=document.pointerLockElement===renderer.domElement;});
    document.addEventListener('mousemove',e=>{if(mouseLocked&&!renderer.xr.isPresenting){camera.rotation.y-=e.movementX*0.0018;camera.rotation.x-=e.movementY*0.0016;camera.rotation.x=THREE.MathUtils.clamp(camera.rotation.x,-1.05,1.05);}});

    let score=0, redScore=0, timeLeft=300, matchActive=false, freeRoamActive=false, cutsceneActive=false, cutsceneTimer=0, lastActionDown=false, toastUntil=0;
    let exploreMessageCooldown=0, lastNearbyLocation='', cutsceneLineIndex=-1;
    let matchMode='exhibition', matchStats={goals:0,assists:0,saves:0,bludgerHits:0,snitchCaught:false};
    let flightEnergy=100, stunTime=0, snitchActive=false, elapsedMatch=0, aiDecisionClock=0, careerAward=0;
    const careerDefaults={played:0,wins:0,losses:0,draws:0,goals:0,snitches:0,xp:0,division:1,explorationXP:0,rings:0,locations:[]};
    let career={...careerDefaults};
    try{career={...careerDefaults,...JSON.parse(localStorage.getItem('quidditchFlightLeagueCareer')||'{}')};}catch(e){}
    career.locations=Array.isArray(career.locations)?career.locations:[];career.collectedRings=Array.isArray(career.collectedRings)?career.collectedRings:[];career.explorationXP=career.explorationXP||0;career.rings=career.rings||0;
    exploreRings.forEach((ring,i)=>{if(career.collectedRings.includes(i)){ring.found=true;ring.mesh.visible=false;ring.light.visible=false;}});
    function saveCareer(){try{localStorage.setItem('quidditchFlightLeagueCareer',JSON.stringify(career));}catch(e){}}
    function renderCareerSummary(){ $('careerSummary').innerHTML='<b style="color:#f3c86b">CAREER RECORD</b> · '+career.played+' matches · '+career.wins+' wins · '+career.losses+' losses · '+career.xp+' XP · Division '+career.division+'<br><span style="color:#8ed8c8">EXPLORATION</span> · '+career.locations.length+'/4 landmarks · '+career.rings+'/7 flight rings · '+career.explorationXP+' exploration XP'; }
    renderCareerSummary();
    let audioContext=null, windGain=null, audioUpdateTimer=0;
    function initAudio(){
      if(!audioContext){
        const AudioCtx=window.AudioContext||window.webkitAudioContext;
        if(!AudioCtx)return;
        audioContext=new AudioCtx();
        const master=audioContext.createGain();master.gain.value=0.42;master.connect(audioContext.destination);
        const sampleRate=audioContext.sampleRate, buffer=audioContext.createBuffer(1,sampleRate*2,sampleRate), data=buffer.getChannelData(0);
        for(let i=0;i<data.length;i++)data[i]=(Math.random()*2-1)*0.35;
        const noise=audioContext.createBufferSource();noise.buffer=buffer;noise.loop=true;
        const filter=audioContext.createBiquadFilter();filter.type='lowpass';filter.frequency.value=420;
        windGain=audioContext.createGain();windGain.gain.value=0.0001;
        noise.connect(filter);filter.connect(windGain);windGain.connect(master);noise.start();
        window.__quidditchMaster=master;
      }
      if(audioContext.state==='suspended')audioContext.resume().catch(()=>{});
    }
    function playCue(notes=[660,880]){
      if(!audioContext||!window.__quidditchMaster)return;
      const start=audioContext.currentTime;
      notes.forEach((frequency,i)=>{
        const osc=audioContext.createOscillator(),gain=audioContext.createGain();
        osc.type='sine';osc.frequency.setValueAtTime(frequency,start+i*0.095);
        gain.gain.setValueAtTime(0.0001,start+i*0.095);
        gain.gain.exponentialRampToValueAtTime(0.10,start+i*0.095+0.025);
        gain.gain.exponentialRampToValueAtTime(0.0001,start+i*0.095+0.28);
        osc.connect(gain);gain.connect(window.__quidditchMaster);osc.start(start+i*0.095);osc.stop(start+i*0.095+0.3);
      });
    }
    const velocity=new THREE.Vector3();
    const forward=new THREE.Vector3();
    const cameraWorld=new THREE.Vector3();
    const throwDirection=new THREE.Vector3();
    let windPhase=0;

    function showMessage(text,seconds=2.2){
      $('message').innerHTML='<span>'+text+'</span>'; toastUntil=performance.now()+seconds*1000;
      vrMessageCtx.clearRect(0,0,1024,128);vrMessageCtx.fillStyle='rgba(4,14,25,.74)';vrMessageCtx.beginPath();vrMessageCtx.roundRect(24,12,976,104,24);vrMessageCtx.fill();
      vrMessageCtx.strokeStyle='rgba(220,240,255,.5)';vrMessageCtx.lineWidth=3;vrMessageCtx.stroke();
      vrMessageCtx.fillStyle='#fff';vrMessageCtx.font='800 44px system-ui, sans-serif';vrMessageCtx.textAlign='center';vrMessageCtx.textBaseline='middle';
      let displayText=text.replace(/<[^>]*>/g,'').replace(/&nbsp;/g,' ');if(displayText.length>38)displayText=displayText.slice(0,36)+'…';
      vrMessageCtx.fillText(displayText,512,66);vrMessageTexture.needsUpdate=true;vrMessage.visible=renderer.xr.isPresenting;
    }
    function updateHud(){
      $('scoreHud').textContent=freeRoamActive?('XP '+career.xp):(score+' — '+redScore);
      const m=Math.floor(timeLeft/60),s=Math.max(0,Math.floor(timeLeft%60)); $('timeHud').textContent=freeRoamActive?'FREE FLIGHT':(m+':'+String(s).padStart(2,'0'));
      $('speedHud').textContent=Math.round(velocity.length()*3.6)+' km/h';
      $('altHud').textContent=Math.round(flightEnergy)+'%';
      const status=freeRoamActive?'FREE FLIGHT · EXPLORE THE GROUNDS':(quaffleHeld?'QUAFFLE · YOU':(quaffleCarrier?'QUAFFLE · '+quaffleCarrier.role.toUpperCase():'QUAFFLE · LOOSE'));
      $('message').dataset.status=status;
      vrHudCtx.clearRect(0,0,1024,220);vrHudCtx.fillStyle='rgba(4,14,25,.72)';vrHudCtx.beginPath();vrHudCtx.roundRect(8,8,1008,204,28);vrHudCtx.fill();
      vrHudCtx.strokeStyle='rgba(205,230,245,.45)';vrHudCtx.lineWidth=3;vrHudCtx.stroke();
      const vals=freeRoamActive?[['CAREER XP',String(career.xp)],['LANDMARKS',career.locations.length+'/4'],['RINGS',career.rings+'/7'],['SPEED',Math.round(velocity.length()*3.6)+' km/h']]:[['BLUE — RED',score+' — '+redScore],['TIME',Math.floor(timeLeft/60)+':'+String(Math.max(0,Math.floor(timeLeft%60))).padStart(2,'0')],['BALL',quaffleHeld?'YOU':(quaffleCarrier?quaffleCarrier.role.toUpperCase():'LOOSE')],['SPEED',Math.round(velocity.length()*3.6)+' km/h']];
      vals.forEach((v,i)=>{const x=28+i*250;vrHudCtx.textAlign='left';vrHudCtx.fillStyle='#93b8c9';vrHudCtx.font='800 25px system-ui, sans-serif';vrHudCtx.fillText(v[0],x,75);vrHudCtx.fillStyle=i===0?'#f3c86b':'#ffffff';vrHudCtx.font='900 43px system-ui, sans-serif';vrHudCtx.fillText(v[1],x,150);});
      vrHudTexture.needsUpdate=true;
    }
    function resetBall(){quaffleHeld=false;quaffleCarrier=null;quaffle.position.set(0,8.5,14);quaffleVelocity.set(0,0,0);}
    function updateResultCareer(){
      if(matchMode==='training')return;
      career.played++;if(score>redScore)career.wins++;else if(score<redScore)career.losses++;else career.draws++;
      career.goals+=matchStats.goals;if(matchStats.snitchCaught)career.snitches++;
      careerAward=25+matchStats.goals*10+(matchStats.assists*5)+(matchStats.snitchCaught?100:0)+(score>redScore?50:0);
      career.xp+=careerAward;if(career.xp>=500*career.division)career.division++;
      saveCareer();renderCareerSummary();
    }
    function startMatch(mode='exhibition'){
      initAudio();matchMode=mode;freeRoamActive=false;cutsceneActive=mode==='career';cutsceneTimer=0;cutsceneLineIndex=-1;
      score=0;redScore=0;timeLeft=300;elapsedMatch=0;matchActive=!cutsceneActive;velocity.set(0,0,0);flightEnergy=100;stunTime=0;snitchActive=false;
      matchStats={goals:0,assists:0,saves:0,bludgerHits:0,snitchCaught:false};
      playerRig.position.set(cutsceneActive?-72:0,cutsceneActive?38:8,cutsceneActive?104:35);playerRig.rotation.set(cutsceneActive?-0.12:0,cutsceneActive?0.48:0,0);camera.rotation.set(cutsceneActive?-0.05:0,0,0);
      broom.visible=!cutsceneActive;resetBall();resetAiPlayers();resetBludgers();snitch.visible=false;
      allPlayers.forEach(p=>p.group.visible=true);bludgers.forEach(b=>b.mesh.visible=true);
      $('result').style.display='none'; $('menu').style.display='none'; $('hud').style.display='block';$('exitButton').style.display='none';$('skipCutscene').style.display=cutsceneActive?'block':'none';
      showMessage(cutsceneActive?'THE FLIGHT LEAGUE — SEASON ONE.':'EXHIBITION MATCH — blue attacks the far hoops.',4); updateHud();
    }
    function startExplore(){
      try{window.speechSynthesis?.cancel();}catch(e){}initAudio();matchMode='explore';matchActive=false;freeRoamActive=true;cutsceneActive=false;velocity.set(0,0,0);flightEnergy=100;stunTime=0;
      playerRig.position.set(0,24,122);playerRig.rotation.set(0,0,0);camera.rotation.set(0,0,0);broom.visible=true;
      resetBall();resetAiPlayers();resetBludgers();snitch.visible=false;
      allPlayers.forEach(p=>p.group.visible=false);bludgers.forEach(b=>b.mesh.visible=false);
      $('result').style.display='none';$('menu').style.display='none';$('hud').style.display='block';$('exitButton').style.display='block';$('skipCutscene').style.display='none';
      showMessage('FREE FLIGHT — explore the castle, lake, forest and training course. Find the glowing rings.',5);updateHud();
    }
    function leaveToMenu(){
      matchActive=false;freeRoamActive=false;cutsceneActive=false;broom.visible=true;allPlayers.forEach(p=>p.group.visible=true);bludgers.forEach(b=>b.mesh.visible=true);
      $('hud').style.display='none';$('result').style.display='none';$('menu').style.display='grid';$('exitButton').style.display='none';$('skipCutscene').style.display='none';renderCareerSummary();
    }
    const introLines=[
      {at:0.3,text:'ANNOUNCER: Welcome to the Flight League. A new season begins today.'},
      {at:2.6,text:'COACH: Keep your head up, stay with your Chasers and trust your flying.'},
      {at:5.0,text:'ANNOUNCER: Blue and Red take their positions. The crowd is on its feet.'},
      {at:7.3,text:'COACH: This is your moment. Make it count.'}
    ];
    function speakCinematicLine(text){
      try{if(!('speechSynthesis' in window)||!window.SpeechSynthesisUtterance)return;const plain=text.replace(/^[A-Z ]+:\s*/,'');window.speechSynthesis.cancel();const utterance=new SpeechSynthesisUtterance(plain);utterance.rate=0.94;utterance.pitch=text.startsWith('COACH:')?0.86:1.0;utterance.volume=0.82;window.speechSynthesis.speak(utterance);}catch(e){}
    }
    function updateCareerCutscene(dt){
      const xr=readXRControls();if(xr.actionDown&&!lastActionDown){skipCareerCutscene();lastActionDown=true;return;}if(!xr.actionDown)lastActionDown=false;
      cutsceneTimer+=dt;
      const frames=[
        {t:0,p:new THREE.Vector3(-72,38,104),r:new THREE.Euler(-0.12,0.48,0)},
        {t:2.6,p:new THREE.Vector3(-42,29,84),r:new THREE.Euler(-0.08,0.26,0)},
        {t:5.0,p:new THREE.Vector3(-17,18,64),r:new THREE.Euler(-0.04,0.10,0)},
        {t:8.2,p:new THREE.Vector3(0,8,35),r:new THREE.Euler(0,0,0)}
      ];
      let a=frames[0],b=frames[frames.length-1];
      for(let i=0;i<frames.length-1;i++){if(cutsceneTimer>=frames[i].t&&cutsceneTimer<=frames[i+1].t){a=frames[i];b=frames[i+1];break;}}
      const k=THREE.MathUtils.clamp((cutsceneTimer-a.t)/(b.t-a.t),0,1),smooth=k*k*(3-2*k);
      playerRig.position.lerpVectors(a.p,b.p,smooth);playerRig.rotation.set(THREE.MathUtils.lerp(a.r.x,b.r.x,smooth),THREE.MathUtils.lerp(a.r.y,b.r.y,smooth),0);
      camera.rotation.set(0,0,0);
      for(let i=0;i<introLines.length;i++)if(cutsceneLineIndex<i&&cutsceneTimer>=introLines[i].at){cutsceneLineIndex=i;showMessage(introLines[i].text,2.7);speakCinematicLine(introLines[i].text);}
      if(cutsceneTimer>=8.25){cutsceneActive=false;matchActive=true;broom.visible=true;playerRig.position.set(0,8,35);playerRig.rotation.set(0,0,0);camera.rotation.set(0,0,0);velocity.set(0,0,0);$('skipCutscene').style.display='none';showMessage('KICK-OFF! Your season starts now.',2.6);updateHud();}
    }
    function skipCareerCutscene(){if(!cutsceneActive)return;try{window.speechSynthesis?.cancel();}catch(e){}cutsceneActive=false;matchActive=true;broom.visible=true;playerRig.position.set(0,8,35);playerRig.rotation.set(0,0,0);camera.rotation.set(0,0,0);velocity.set(0,0,0);$('skipCutscene').style.display='none';showMessage('KICK-OFF! Your season starts now.',2.2);updateHud();}
    function updateExploration(dt,t){
      exploreMessageCooldown=Math.max(0,exploreMessageCooldown-dt);
      let nearest=null,nearestD=Infinity;
      for(const loc of locationMarkers){const d=playerRig.position.distanceTo(loc.position);if(d<loc.radius&&d<nearestD){nearest=loc;nearestD=d;}}
      if(nearest&&nearest.name!==lastNearbyLocation){lastNearbyLocation=nearest.name;if(!career.locations.includes(nearest.name)){career.locations.push(nearest.name);career.explorationXP+=100;career.xp+=100;if(career.xp>=500*career.division)career.division++;saveCareer();renderCareerSummary();showMessage('LANDMARK DISCOVERED: '+nearest.name+' · +100 XP',3.3);playCue([600,820,1040]);}else if(exploreMessageCooldown<=0){showMessage('LOCATION: '+nearest.name,1.5);exploreMessageCooldown=3;}}
      if(!nearest)lastNearbyLocation='';
      for(let i=0;i<exploreRings.length;i++){const ring=exploreRings[i];if(ring.found){ring.mesh.visible=false;ring.light.visible=false;continue;}ring.mesh.rotation.z=Math.sin(t*1.5+ring.position.x)*0.18;ring.mesh.rotation.y+=dt*0.25;if(playerRig.position.distanceTo(ring.position)<6.4){ring.found=true;ring.mesh.visible=false;ring.light.visible=false;if(!career.collectedRings.includes(i)){career.collectedRings.push(i);career.rings++;career.explorationXP+=50;career.xp+=50;if(career.xp>=500*career.division)career.division++;saveCareer();renderCareerSummary();showMessage('FLIGHT RING CLEARED · +50 XP',2.2);playCue([740,990]);}}}
      $('scoreHud').textContent='XP '+career.xp;$('timeHud').textContent='FREE FLIGHT';$('message').dataset.status='EXPLORE · '+career.locations.length+'/4 LANDMARKS · '+career.rings+'/7 RINGS';
      const vals=[['CAREER XP',String(career.xp)],['LANDMARKS',career.locations.length+'/4'],['FLIGHT RINGS',career.rings+'/7'],['SPEED',Math.round(velocity.length()*3.6)+' km/h']];
      vrHudCtx.clearRect(0,0,1024,220);vrHudCtx.fillStyle='rgba(4,14,25,.72)';vrHudCtx.beginPath();vrHudCtx.roundRect(8,8,1008,204,28);vrHudCtx.fill();vrHudCtx.strokeStyle='rgba(205,230,245,.45)';vrHudCtx.lineWidth=3;vrHudCtx.stroke();
      vals.forEach((v,i)=>{const x=28+i*250;vrHudCtx.textAlign='left';vrHudCtx.fillStyle='#93b8c9';vrHudCtx.font='800 25px system-ui, sans-serif';vrHudCtx.fillText(v[0],x,75);vrHudCtx.fillStyle=i===0?'#f3c86b':'#ffffff';vrHudCtx.font='900 43px system-ui, sans-serif';vrHudCtx.fillText(v[1],x,150);});vrHudTexture.needsUpdate=true;
    }
    function finishMatch(reason){
      if(!matchActive)return;matchActive=false;$('hud').style.display='none';
      const win=score>redScore,draw=score===redScore;
      $('resultTitle').textContent=reason==='snitch'?'GOLDEN SNITCH CAUGHT!':(draw?'MATCH DRAW':(win?'VICTORY':'DEFEAT'));
      $('resultScore').textContent=score+' — '+redScore;
      $('resultLine').textContent=reason==='snitch'?'The Seeker caught the Snitch. The match is over. '+matchStats.goals+' goals, '+matchStats.assists+' assists and '+matchStats.saves+' keeper saves.':'The final whistle has blown. '+matchStats.goals+' goals, '+matchStats.assists+' assists and '+matchStats.saves+' keeper saves.';
      updateResultCareer();$('careerLine').textContent=matchMode==='training'?'Training complete · no career points':('CAREER +'+careerAward+' XP · '+career.xp+' TOTAL XP · DIVISION '+career.division);
      $('result').style.display='grid';
    }
    function doAction(){
      if(!matchActive)return;
      camera.getWorldPosition(cameraWorld);
      if(!snitchActive&&cameraWorld.distanceTo(snitch.position)<2.4){showMessage('The Snitch has not entered play yet!',1.2);}
      if(quaffleCarrier&&quaffleCarrier.team==='red'&&cameraWorld.distanceTo(quaffleCarrier.group.position)<2.7){quaffleCarrier=null;quaffleHeld=true;quaffleVelocity.set(0,0,0);playCue([520,760]);showMessage('CLEAN TACKLE — YOU HAVE THE QUAFFLE!',1.8);updateHud();return;}
      if(!quaffleHeld && !quaffleCarrier && cameraWorld.distanceTo(quaffle.position)<3.15){quaffleHeld=true;quaffleVelocity.set(0,0,0);playCue([520,760]);showMessage('QUAFFLE SECURED — aim for the far hoops or pass with A / Q!',2.5);updateHud();return;}
      if(quaffleHeld){throwQuaffle();return;}
      if(snitchActive&&cameraWorld.distanceTo(snitch.position)<1.9){catchSnitch('blue');return;}
      if(cameraWorld.distanceTo(quaffle.position)<7)showMessage('A little closer to the Quaffle.',1.2);
    }
    function throwQuaffle(){
      if(!quaffleHeld)return;
      camera.getWorldDirection(throwDirection);quaffleHeld=false;quaffleCarrier=null;
      camera.getWorldPosition(cameraWorld);
      quaffle.position.copy(cameraWorld).addScaledVector(throwDirection,1.35).add(new THREE.Vector3(0,-0.18,0));
      quaffleVelocity.copy(throwDirection).multiplyScalar(23+velocity.length()*0.32);quaffleVelocity.addScaledVector(velocity,0.42);
      playCue([420]);showMessage('QUAFFLE THROWN — follow your shot!',1.3);updateHud();
    }
    function passBall(){
      if(!matchActive||!quaffleHeld)return;
      const available=teamBlue.filter(p=>p.role==='chaser');
      let best=null,bestScore=-Infinity;
      playerRig.getWorldDirection(forward);
      for(const p of available){
        const delta=new THREE.Vector3().subVectors(p.group.position,playerRig.position);const distance=delta.length();delta.normalize();
        const value=delta.dot(forward)*2-distance*0.012;
        if(value>bestScore){bestScore=value;best=p;}
      }
      if(!best){throwQuaffle();return;}
      camera.getWorldPosition(cameraWorld);quaffleHeld=false;quaffleCarrier=null;quaffle.position.copy(cameraWorld).addScaledVector(forward,1.25);
      const target=best.group.position.clone().add(new THREE.Vector3(0,0.5,0));const dir=target.sub(quaffle.position).normalize();
      quaffleVelocity.copy(dir).multiplyScalar(24).addScaledVector(velocity,0.18);lastPassTarget=best;playCue([580,760]);showMessage('PASS TO '+best.name.toUpperCase()+'!',1.5);updateHud();
    }
    function swingBatter(){
      if(!matchActive)return;
      const me=new THREE.Vector3();playerRig.getWorldPosition(me);let nearest=null,dist=Infinity;
      for(const b of bludgers){const d=me.distanceTo(b.mesh.position);if(d<dist){dist=d;nearest=b;}}
      if(nearest&&dist<5){const target=nearest.target&&nearest.target.team==='blue'?teamRed.find(p=>p.role==='chaser'):teamRed.find(p=>p.role==='chaser');if(target){const dir=target.group.position.clone().sub(nearest.mesh.position).normalize();nearest.velocity.copy(dir.multiplyScalar(24));nearest.target=target;playCue([260,520]);showMessage('BLUDGER BATTED TOWARD THE RED CHASERS!',1.5);}}
      else showMessage('No Bludger close enough to hit.',1.1);
    }
    function catchSnitch(team){
      if(!matchActive||!snitchActive)return;
      if(team==='blue'){score+=150;matchStats.snitchCaught=true;updateHud();playCue([660,880,1100,1320]);showMessage('GOLDEN SNITCH CAUGHT · +150!',2);finishMatch('snitch');}
      else{redScore+=150;updateHud();playCue([330,260,190]);showMessage('THE RED SEEKER CAUGHT THE SNITCH!',2);finishMatch('snitch');}
    }
    $('desktopStart').addEventListener('click',()=>startMatch('exhibition'));
    $('careerStart').addEventListener('click',()=>startMatch('career'));
    $('exploreStart').addEventListener('click',startExplore);
    $('exitButton').addEventListener('click',leaveToMenu);
    $('skipCutscene').addEventListener('click',skipCareerCutscene);
    $('howButton').addEventListener('click',()=>{const t=$('howText');t.style.display=t.style.display==='none'?'block':'none';});
    $('againButton').addEventListener('click',()=>startMatch(matchMode));
    $('menuButton').addEventListener('click',leaveToMenu);
    renderer.xr.addEventListener('sessionstart',()=>{if(!matchActive&&!freeRoamActive&&!cutsceneActive)startMatch('exhibition');});
    renderer.xr.addEventListener('sessionend',()=>{if(matchActive)finishMatch('time');$('menu').style.display='grid';$('hud').style.display='none';});

    function readXRControls(){
      let leftX=0,leftY=0,rightX=0,rightY=0,boost=false,actionDown=false,passDown=false,batterDown=false,menuDown=false;
      const session=renderer.xr.getSession();
      if(session){for(const source of session.inputSources){const gp=source.gamepad;if(!gp)continue;const a=gp.axes;const sx=a.length>=4?a[2]:(a[0]||0),sy=a.length>=4?a[3]:(a[1]||0);
        if(source.handedness==='left'){leftX=sx;leftY=sy;}if(source.handedness==='right'){rightX=sx;rightY=sy;}
        if(gp.buttons?.[0]?.pressed)actionDown=true;
        if(gp.buttons?.[4]?.pressed)passDown=true;
        if(gp.buttons?.[5]?.pressed||gp.buttons?.[1]?.pressed)boost=true;
        if(gp.buttons?.[3]?.pressed)batterDown=true;if(gp.buttons?.[6]?.pressed||(source.handedness==='left'&&gp.buttons?.[3]?.pressed))menuDown=true;
      }}
      return {leftX,leftY,rightX,rightY,boost,actionDown,passDown,batterDown,menuDown};
    }

    function updateFlight(dt){
      const xr=readXRControls();
      let turn=0,throttle=0,pitch=0,bank=0,boost=keys.ShiftLeft||keys.ShiftRight;
      if(renderer.xr.isPresenting){
        turn=xr.leftX;throttle=Math.max(0,-xr.leftY)-Math.max(0,xr.leftY)*0.7;pitch=-xr.rightY;bank=xr.rightX;boost=boost||xr.boost;if(freeRoamActive&&xr.menuDown&&!lastMenuDown)leaveToMenu();lastMenuDown=xr.menuDown;
        if(xr.actionDown&&!lastActionDown)doAction();lastActionDown=xr.actionDown;
        if(xr.passDown&&!passPressed)passBall();passPressed=xr.passDown;
        if(xr.batterDown&&!beaterPressed)swingBatter();beaterPressed=xr.batterDown;
      }else{
        turn=(keys.KeyD?1:0)-(keys.KeyA?1:0);throttle=(keys.KeyW?1:0)-(keys.KeyS?0.72:0);
        pitch=(keys.ArrowUp?1:0)-(keys.ArrowDown?1:0);bank=(keys.ArrowRight?1:0)-(keys.ArrowLeft?1:0);
      }
      if(keys.KeyQ&&!passPressed){passBall();passPressed=true;}if(!keys.KeyQ)passPressed=false;
      if(keys.KeyF&&!beaterPressed){swingBatter();beaterPressed=true;}if(!keys.KeyF)beaterPressed=false;
      const energyCost=boost&&throttle>0?19*dt:0;flightEnergy=Math.max(0,Math.min(100,flightEnergy-energyCost+(boost?0:8*dt)));
      const boosting=boost&&flightEnergy>1&&throttle>0&&stunTime<=0;
      playerRig.rotation.y-=turn*0.94*dt;
      playerRig.rotation.x=THREE.MathUtils.clamp(playerRig.rotation.x+pitch*0.55*dt,-0.68,0.68);
      playerRig.rotation.z=THREE.MathUtils.damp(playerRig.rotation.z,-turn*0.28-bank*0.18,3.8,dt);
      // Flight follows the broom heading, not head direction, so the player can look around independently in VR.
      playerRig.getWorldDirection(forward).normalize();
      const thrust=throttle>0?throttle:0,braking=throttle<0?-throttle:0;
      velocity.addScaledVector(forward,thrust*(boosting?30:17)*dt);
      if(braking>0)velocity.multiplyScalar(Math.max(0,1-braking*2.9*dt));
      // Lift rises with forward speed; gravity and drag make diving and climbing feel weighty.
      const lift=Math.min(1.0,velocity.length()/24)*0.78;
      velocity.y+=(lift-0.72)*dt;
      velocity.x+=Math.sin(windPhase*0.55+playerRig.position.z*0.02)*0.38*dt;
      windPhase+=dt;velocity.multiplyScalar(Math.max(0,1-(boosting?0.105:0.19)*dt));
      const maxSpeed=freeRoamActive?(boosting?52:39):(boosting?39:31);if(velocity.length()>maxSpeed)velocity.setLength(maxSpeed);
      playerRig.position.addScaledVector(velocity,dt);
      if(freeRoamActive){
        playerRig.position.x=THREE.MathUtils.clamp(playerRig.position.x,-650,650);
        playerRig.position.z=THREE.MathUtils.clamp(playerRig.position.z,-720,720);
        playerRig.position.y=THREE.MathUtils.clamp(playerRig.position.y,2.4,190);
      }else{
        playerRig.position.x=THREE.MathUtils.clamp(playerRig.position.x,-48,48);
        playerRig.position.z=THREE.MathUtils.clamp(playerRig.position.z,-68,68);
        playerRig.position.y=THREE.MathUtils.clamp(playerRig.position.y,2.4,42);
      }
      if(stunTime>0)stunTime=Math.max(0,stunTime-dt);
      broom.rotation.z=THREE.MathUtils.damp(broom.rotation.z,Math.sin(performance.now()*0.0018)*0.018+playerRig.rotation.z*0.5,3,dt);
    }

    let lastPassTarget=null,lastMenuDown=false;
    function updateQuaffle(dt){
      camera.getWorldPosition(cameraWorld);
      if(quaffleHeld){playerRig.getWorldDirection(throwDirection);quaffle.position.copy(cameraWorld).addScaledVector(throwDirection,1.45).add(new THREE.Vector3(0,-0.22,0));quaffle.rotation.x+=dt*1.5;quaffle.rotation.z+=dt*1.1;return;}
      if(quaffleCarrier){const carrier=quaffleCarrier;const fwd=new THREE.Vector3(0,0,-1).applyQuaternion(carrier.group.quaternion);quaffle.position.copy(carrier.group.position).addScaledVector(fwd,1.7).add(new THREE.Vector3(0,0.45,0));quaffleVelocity.set(0,0,0);return;}
      previousBallPos.copy(quaffle.position);quaffleVelocity.y-=9.2*dt;quaffleVelocity.multiplyScalar(Math.max(0,1-0.05*dt));quaffle.position.addScaledVector(quaffleVelocity,dt);
      quaffle.rotation.x+=dt*2.2;quaffle.rotation.z+=dt*1.7;
      if(quaffle.position.y<1.0){quaffle.position.y=1.0;quaffleVelocity.y=Math.abs(quaffleVelocity.y)*0.42;quaffleVelocity.x*=0.82;quaffleVelocity.z*=0.82;}
      // Catch passes and loose balls; keepers and seekers are not eligible to take possession.
      for(const p of [...teamBlue,...teamRed]){if(p.role!=='chaser')continue;if(quaffle.position.distanceTo(p.group.position)<1.7&&quaffleVelocity.length()>1.5){quaffleCarrier=p;quaffleVelocity.set(0,0,0);if(p.team==='blue'&&lastPassTarget===p){matchStats.assists++;showMessage('CLEAN PASS — '+p.name.toUpperCase()+' HAS IT!',1.4);}lastPassTarget=null;return;}}
      for(const center of hoopCenters){
        const dz=quaffle.position.z-previousBallPos.z;
        const crossed=(previousBallPos.z-center.z)*(quaffle.position.z-center.z)<=0&&Math.abs(dz)>0.2;
        if(crossed){
          const f=THREE.MathUtils.clamp((center.z-previousBallPos.z)/dz,0,1);
          const x=THREE.MathUtils.lerp(previousBallPos.x,quaffle.position.x,f),y=THREE.MathUtils.lerp(previousBallPos.y,quaffle.position.y,f);
          if(Math.hypot(x-center.x,y-center.y)<1.28){
            // A keeper can make a save if positioned on the shot line.
            const defendingTeam=center.z>0?'blue':'red',keeper=(defendingTeam==='blue'?teamBlue:teamRed).find(p=>p.role==='keeper');
            const shotPoint=new THREE.Vector3(x,y,center.z);const saved=keeper&&keeper.group.position.distanceTo(shotPoint)<2.4&&Math.random()<0.72;
            if(saved){matchStats.saves++;quaffleVelocity.multiplyScalar(-0.45);quaffleVelocity.y+=3;playCue([300,420]);showMessage('WHAT A SAVE BY THE KEEPER!',1.7);}
            else{if(defendingTeam==='blue')redScore+=10;else score+=10;if(defendingTeam==='red')matchStats.goals++;updateHud();playCue([740,990]);showMessage((defendingTeam==='red'?'BLUE TEAM':'RED TEAM')+' GOAL · +10',2);resetBall();return;}
          }
        }
      }
      if(quaffle.position.length()>180||Math.abs(quaffle.position.x)>90||Math.abs(quaffle.position.z)>105)resetBall();
    }

    function updateSnitch(t,dt){
      if(!snitchActive){snitch.visible=false;return;}
      snitch.visible=true;
      const x=25*Math.sin(t*0.78)+13*Math.sin(t*1.71),y=15+5.4*Math.sin(t*2.1)+1.4*Math.sin(t*3.7),z=-6+34*Math.cos(t*0.7)+7*Math.sin(t*1.6);
      snitch.position.set(x,y,z);snitch.rotation.y=Math.sin(t*1.1)*0.55;wings[0].rotation.z=Math.sin(t*24)*0.62-0.18;wings[1].rotation.z=-Math.sin(t*24)*0.62+0.18;snitchBall.rotation.y+=dt*2.5;
      // Opposing Seekers actively pursue the Snitch; only the AI closest to it can finish a catch.
      for(const p of [...teamBlue,...teamRed])if(p.role==='seeker'&&p.group.position.distanceTo(snitch.position)<1.35&&Math.random()<0.011){catchSnitch(p.team);return;}
      playerRig.getWorldPosition(cameraWorld);
      if(matchActive&&cameraWorld.distanceTo(snitch.position)<1.9&&renderer.xr.isPresenting===false){} // trigger/key is still required to catch it
    }

    // 7-a-side teams: the user is Blue's third Chaser; every other position is AI-controlled.
    const teamBlue=[],teamRed=[],allPlayers=[];
    function makeRider(team,role,index){
      const g=new THREE.Group(),blue=team==='blue',cloth=blue?mat(0x245d91,0.67):mat(0x8e3039,0.67),trim=blue?mat(0x9bc7e4,0.5,0.2):mat(0xe4b3a5,0.5,0.2);
      const robe=new THREE.Mesh(new THREE.CapsuleGeometry(0.34,0.76,5,10),cloth);robe.rotation.x=Math.PI/2;robe.position.y=0.15;g.add(robe);
      const chest=new THREE.Mesh(new THREE.BoxGeometry(0.48,0.14,0.15),trim);chest.position.set(0,0.34,0.13);g.add(chest);
      const collar=new THREE.Mesh(new THREE.TorusGeometry(0.23,0.055,7,18),trim);collar.position.set(0,0.48,0.04);collar.rotation.x=Math.PI/2;g.add(collar);
      const head=new THREE.Mesh(new THREE.SphereGeometry(0.225,16,12),mat([0xd6ac8b,0x9b6b4d,0xf0c7a2][index%3],0.85));head.position.set(0,0.64,-0.02);g.add(head);
      const hair=new THREE.Mesh(new THREE.SphereGeometry(0.235,12,9),mat(index%2?0x34251e:0x5b4632));hair.scale.set(1,0.52,1);hair.position.set(0,0.79,-0.035);g.add(hair);
      const nose=new THREE.Mesh(new THREE.SphereGeometry(0.055,8,6),mat(0xc58e71,0.85));nose.scale.set(0.6,0.75,1);nose.position.set(0,0.61,-0.235);g.add(nose);
      const belt=addBox(g,0.60,0.095,0.19,trim,[0,0.02,0.05]);
      const shoulderGeo=new THREE.SphereGeometry(0.19,10,8);
      for(const side of [-1,1]){const pad=new THREE.Mesh(shoulderGeo,trim);pad.scale.set(1.25,0.76,1);pad.position.set(side*0.39,0.32,0.01);g.add(pad);}
      // Layered trailing cloak, glove cuffs and riding boots add silhouette at flying distance.
      const cape=new THREE.Mesh(new THREE.ConeGeometry(0.52,1.45,8),cloth);cape.rotation.x=Math.PI/2;cape.position.set(0,-0.03,1.05);cape.scale.set(1,1,0.74);g.add(cape);
      const armGeo=new THREE.CapsuleGeometry(0.095,0.48,3,7);
      for(const side of [-1,1]){const arm=new THREE.Mesh(armGeo,cloth);arm.position.set(side*0.43,0.18,0.04);arm.rotation.z=side*0.72;g.add(arm);const glove=new THREE.Mesh(new THREE.SphereGeometry(0.12,8,7),darkMat);glove.position.set(side*0.63,0.03,-0.03);g.add(glove);const leg=new THREE.Mesh(new THREE.CapsuleGeometry(0.12,0.42,3,7),darkMat);leg.rotation.x=Math.PI/2;leg.position.set(side*0.19,-0.33,0.26);g.add(leg);}
      const crest=new THREE.Mesh(new THREE.CircleGeometry(0.11,6),goldMat);crest.position.set(0,0.34,0.215);g.add(crest);
      const broomStick=new THREE.Mesh(new THREE.CylinderGeometry(0.045,0.06,2.05,8),woodMat);broomStick.rotation.x=Math.PI/2;broomStick.position.set(0,-0.2,0.93);g.add(broomStick);
      const bristles=new THREE.Mesh(new THREE.ConeGeometry(0.22,0.62,7),mat(0x85542e));bristles.rotation.x=-Math.PI/2;bristles.position.set(0,-0.2,2.02);g.add(bristles);
      if(role==='beater'){
        const bat=new THREE.Mesh(new THREE.CylinderGeometry(0.055,0.09,1.25,8),woodMat);bat.rotation.z=0.55;bat.position.set(0.62,0.24,-0.1);g.add(bat);
      }
      const number=new THREE.Mesh(new THREE.PlaneGeometry(0.26,0.22),new THREE.MeshBasicMaterial({color:0xffffff,side:THREE.DoubleSide}));number.position.set(0,0.23,0.205);g.add(number);
      scene.add(g);
      return {team,role,index,name:(role==='keeper'?'Keeper':role==='seeker'?'Seeker':role==='beater'?'Beater':'Chaser')+' '+(index+1),group:g,velocity:new THREE.Vector3(),actionCooldown:2+Math.random()*2,batCooldown:1+Math.random()*2,stunned:0,releasedUntil:0};
    }
    function resetAiPlayers(){
      for(const p of allPlayers)scene.remove(p.group);allPlayers.length=0;teamBlue.length=0;teamRed.length=0;
      const blueRoles=['chaser','chaser','keeper','beater','beater','seeker'];
      const redRoles=['chaser','chaser','chaser','keeper','beater','beater','seeker'];
      blueRoles.forEach((r,i)=>{const p=makeRider('blue',r,i);p.group.position.set((i%3-1)*11,9+(i%2)*2,20-i*6);teamBlue.push(p);allPlayers.push(p);});
      redRoles.forEach((r,i)=>{const p=makeRider('red',r,i);p.group.position.set((i%3-1)*11,9+(i%2)*2,-20+i*6);teamRed.push(p);allPlayers.push(p);});
    }

    const bludgers=[];
    function resetBludgers(){for(const b of bludgers)scene.remove(b.mesh);bludgers.length=0;for(let i=0;i<2;i++){
      const mesh=new THREE.Group();const ball=new THREE.Mesh(new THREE.SphereGeometry(0.62,18,14),mat(0x171d24,0.22,0.82));mesh.add(ball);
      const band=new THREE.Mesh(new THREE.TorusGeometry(0.63,0.055,6,24),mat(0x6d7780,0.3,0.8));band.rotation.x=Math.PI/2;mesh.add(band);
      const glow=new THREE.PointLight(0x9eb0c0,0.3,3);mesh.add(glow);mesh.position.set(i?7:-7,13,i?4:-4);scene.add(mesh);
      bludgers.push({mesh,velocity:new THREE.Vector3(),target:null,hitCooldown:0,phase:i*2.4});
    }}

    function updateAi(dt,t){
      if(!matchActive)return;
      aiDecisionClock-=dt;
      const ball=quaffle.position;
      for(const p of allPlayers){
        p.actionCooldown-=dt;p.batCooldown-=dt;p.stunned=Math.max(0,p.stunned-dt);
        const blue=p.team==='blue',attackZ=blue?-55:55,defendZ=blue?55:-55;let target=new THREE.Vector3();
        if(p.role==='keeper'){
          target.set(THREE.MathUtils.clamp(ball.x,-10,10),THREE.MathUtils.clamp(7+Math.max(0,ball.y-7)*0.35,6,17),defendZ+(blue?1.0:-1.0));
        }else if(p.role==='seeker'){
          target.copy(snitch.position).add(new THREE.Vector3(blue?1.1:-1.1,0.5,blue?2:-2));
        }else if(p.role==='beater'){
          const b=bludgers[p.index%2];target.copy(b.mesh.position).add(new THREE.Vector3(blue?-2:2,2,blue?2:-2));
        }else if(quaffleCarrier===p){
          target.set(THREE.MathUtils.clamp((blue?-1:1)*3,-8,8),10,attackZ+(blue?1:-1)*15);
          if(p.actionCooldown<=0){
            const distance=Math.abs(p.group.position.z-attackZ);
            if(distance<31){const hoop=hoopCenters.filter(h=>blue?h.z<0:h.z>0).sort((a,b)=>Math.abs(a.x-p.group.position.x)-Math.abs(b.x-p.group.position.x))[0]||hoopCenters[blue?0:3];
              quaffle.position.copy(p.group.position).add(new THREE.Vector3(0,0.4,blue?-1.7:1.7));const aim=hoop.clone().sub(quaffle.position);aim.y+=Math.min(8,aim.length()*0.16);aim.normalize();quaffleVelocity.copy(aim).multiplyScalar(24);quaffleCarrier=null;playCue([500,680]);p.actionCooldown=3.5+Math.random()*2;p.releasedUntil=elapsedMatch+1.0;
            }else{
              const mates=(blue?teamBlue:teamRed).filter(q=>q!==p&&q.role==='chaser');const mate=mates.sort((a,b)=>a.group.position.distanceTo(p.group.position)-b.group.position.distanceTo(p.group.position))[0];
              if(mate&&Math.random()<0.75){quaffle.position.copy(p.group.position);const aim=mate.group.position.clone().add(new THREE.Vector3(0,0.3,0)).sub(quaffle.position).normalize();quaffleVelocity.copy(aim).multiplyScalar(22);quaffleCarrier=null;p.actionCooldown=2.8+Math.random()*1.8;p.releasedUntil=elapsedMatch+0.9;}
              else p.actionCooldown=0.8;
            }
          }
        }else if(p.role==='chaser'){
          const ownBall=quaffleCarrier&&quaffleCarrier.team===p.team;
          if(!quaffleCarrier&&!quaffleHeld)target.copy(ball).add(new THREE.Vector3(blue?1:-1,2,blue?3:-3));
          else if(ownBall)target.set((p.index-1)*5,10,attackZ+(blue?1:-1)*23);
          else if(quaffleHeld&&blue){if(blue)target.set((p.index-1)*6,10,playerRig.position.z-7);}
          else if(quaffleHeld&&!blue)target.copy(playerRig.position).add(new THREE.Vector3(0,0.6,0));
          else target.set(ball.x*0.65,10,ball.z+(blue?7:-7));
        }
        target.x=THREE.MathUtils.clamp(target.x,-39,39);target.y=THREE.MathUtils.clamp(target.y,5,34);target.z=THREE.MathUtils.clamp(target.z,-51,51);
        const speed=p.role==='seeker'?15:(p.role==='keeper'?8:(p.role==='beater'?10:12));
        if(p.stunned<=0){const diff=target.sub(p.group.position);const step=Math.min(1,dt*speed/Math.max(4,diff.length()));p.group.position.addScaledVector(diff,step);const dir=target.clone().sub(p.group.position);if(dir.lengthSq()>0.05)p.group.rotation.y=Math.atan2(-dir.x,-dir.z);p.group.position.y+=Math.sin(t*4+p.index)*0.006;}
        // Chasers claim unowned balls; the player can still take it first.
        if(p.role==='chaser'&&!quaffleHeld&&!quaffleCarrier&&elapsedMatch>p.releasedUntil&&p.group.position.distanceTo(ball)<1.8){quaffleCarrier=p;quaffleVelocity.set(0,0,0);showMessage(p.team==='blue'?p.name.toUpperCase()+' HAS THE QUAFFLE':'RED CHASERS HAVE POSSESSION',1.25);}
        if(p.role==='chaser'&&p.team==='red'&&quaffleHeld&&p.group.position.distanceTo(playerRig.position)<2.2){quaffleHeld=false;quaffleCarrier=p;quaffleVelocity.set(0,0,0);playCue([220,160]);showMessage('RED CHASER TACKLES YOU — WIN IT BACK!',1.7);}
        // Beaters swing at nearby Bludgers and send them toward the opposition.
        if(p.role==='beater'&&p.batCooldown<=0){const b=bludgers[p.index%2];if(p.group.position.distanceTo(b.mesh.position)<5){const targetPlayer=(p.team==='blue'?teamRed:teamBlue).filter(q=>q.role==='chaser').sort((a,c)=>a.group.position.distanceTo(b.mesh.position)-c.group.position.distanceTo(b.mesh.position))[0];if(targetPlayer){b.target=targetPlayer;b.velocity.copy(targetPlayer.group.position.clone().sub(b.mesh.position).normalize().multiplyScalar(18));p.batCooldown=4+Math.random()*2;}}}
      }
      updateBludgers(dt,t);
      if(aiDecisionClock<=0){aiDecisionClock=0.5;for(const p of [...teamBlue,...teamRed])if(p.role==='keeper'){
        // Keeper positioning is refreshed frequently, but the keeper only saves shots near their own goal.
        p.group.position.x=THREE.MathUtils.damp(p.group.position.x,THREE.MathUtils.clamp(ball.x,-9,9),3,0.5);
      }}
    }

    function updateBludgers(dt,t){
      const playerPos=playerRig.position;
      for(const b of bludgers){
        b.hitCooldown=Math.max(0,b.hitCooldown-dt);
        if(!b.target||b.target.stunned>0||Math.random()<0.006){
          const candidates=allPlayers.filter(p=>p.role==='chaser');let chosen=candidates[0],best=Infinity;
          for(const p of candidates){const d=p.group.position.distanceTo(b.mesh.position)+(p.team==='blue'?1.5:0);if(d<best){best=d;chosen=p;}}
          b.target=chosen;
        }
        if(b.target){const aim=b.target.group.position.clone().add(new THREE.Vector3(0,0.6,0)).sub(b.mesh.position).normalize();b.velocity.lerp(aim.multiplyScalar(12),Math.min(1,dt*1.4));}
        b.mesh.position.addScaledVector(b.velocity,dt);b.mesh.position.y+=Math.sin(t*5+b.phase)*0.018;b.mesh.rotation.x+=dt*2.4;b.mesh.rotation.z+=dt*1.8;
        if(b.mesh.position.distanceTo(playerPos)<1.7&&b.hitCooldown<=0){b.hitCooldown=2.8;stunTime=1.25;velocity.add(new THREE.Vector3((Math.random()-0.5)*7,3,(Math.random()-0.5)*7));if(quaffleHeld){quaffleHeld=false;quaffleCarrier=null;quaffle.position.copy(playerPos).add(new THREE.Vector3(0,0,-1));quaffleVelocity.set((Math.random()-0.5)*7,2,-9);}matchStats.bludgerHits++;playCue([180,120]);showMessage('BLUDGER HIT! STEER CLEAR AND RECOVER!',1.8);}
        if(b.target&&b.mesh.position.distanceTo(b.target.group.position)<1.45&&b.hitCooldown<=0.2){b.target.stunned=1.1;if(quaffleCarrier===b.target){quaffleCarrier=null;quaffle.position.copy(b.target.group.position);quaffleVelocity.set((Math.random()-0.5)*5,2,5);}b.hitCooldown=2.8;b.velocity.multiplyScalar(-0.7);}
        if(Math.abs(b.mesh.position.x)>52||Math.abs(b.mesh.position.z)>70)b.mesh.position.set((Math.random()-0.5)*12,12,(Math.random()-0.5)*15);
      }
    }

    function updateFlyers(t){
      for(const f of flyers){const i=f.index,a=t*(0.16+i*0.012)+i*1.04;const x=Math.sin(a)*(18+(i%3)*5),z=Math.cos(a*0.82)*(27+(i%2)*8),y=11+Math.sin(a*1.9+i)*4.0;f.group.position.set(x,y,z);f.group.rotation.y=Math.atan2(Math.cos(a)*0.16,Math.sin(a*0.82)*0.13)+Math.PI;f.group.rotation.z=Math.sin(a*1.9)*0.12;}
    }

    let lastTime=performance.now();
    function animate(){
      const now=performance.now(),dt=Math.min((now-lastTime)/1000,0.04);lastTime=now;
      const t=now*0.001;
      if(cutsceneActive){updateCareerCutscene(dt);}
      else if(matchActive){
        elapsedMatch+=dt;updateFlight(dt);updateAi(dt,t);updateQuaffle(dt);
        if(elapsedMatch>24&&!snitchActive){snitchActive=true;snitch.visible=true;playCue([720,920]);showMessage('THE GOLDEN SNITCH IS IN PLAY — SEEKERS, GO!',2.6);}
        if(timeLeft>0){timeLeft-=dt;if(timeLeft<=0){timeLeft=0;showMessage('REGULATION TIME — PLAY CONTINUES UNTIL THE SNITCH IS CAUGHT!',3);}}
        updateHud();audioUpdateTimer+=dt;if(audioUpdateTimer>0.15&&windGain&&audioContext){audioUpdateTimer=0;const level=0.003+Math.min(velocity.length()/39,1)*0.03;windGain.gain.setTargetAtTime(level,audioContext.currentTime,0.12);}
      }else if(freeRoamActive){updateFlight(dt);updateExploration(dt,t);audioUpdateTimer+=dt;if(audioUpdateTimer>0.15&&windGain&&audioContext){audioUpdateTimer=0;const level=0.002+Math.min(velocity.length()/52,1)*0.025;windGain.gain.setTargetAtTime(level,audioContext.currentTime,0.12);}}
      vrHud.visible=renderer.xr.isPresenting&&(matchActive||freeRoamActive);vrMessage.visible=renderer.xr.isPresenting&&performance.now()<toastUntil;
      updateSnitch(t,dt);updateFlyers(t);
      for(let i=0;i<clouds.length;i++){clouds[i].position.x+=Math.sin(t*0.05+i)*0.006;}
      lightDots.rotation.y=Math.sin(t*0.12)*0.025;
      renderer.render(scene,camera);
    }
    renderer.setAnimationLoop(animate);

    window.addEventListener('resize',()=>{
      camera.aspect=window.innerWidth/window.innerHeight;camera.updateProjectionMatrix();renderer.setSize(window.innerWidth,window.innerHeight);
    });
    resetAiPlayers();resetBludgers();snitch.visible=false;updateHud();
  </script>
</body>
</html>
