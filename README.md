<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <script src="https://aframe.io/releases/1.4.2/aframe.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/ar.js@3.4.5/aframe/build/aframe-ar.js"></script>
  <style>
    #counter {
      position: fixed;
      top: 10px;
      left: 10px;
      color: white;
      font-size: 20px;
      font-family: sans-serif;
      z-index: 10;
      background: rgba(0,0,0,0.4);
      padding: 6px 10px;
      border-radius: 8px;
    }
  </style>
</head>

<body style="margin:0; overflow:hidden;">
<div id="counter">割れた数：0</div>

<a-scene embedded arjs="sourceType: webcam; debugUIEnabled: false;">
  <a-camera id="cam"></a-camera>
</a-scene>

<script>
let popCount = 0;
const scene = document.querySelector('a-scene');

AFRAME.registerComponent('bubble-near-pop', {
  tick: function () {
    const cam = document.querySelector('#cam').object3D;
    const bubble = this.el.object3D;

    const camPos = new THREE.Vector3();
    const bubblePos = new THREE.Vector3();
    cam.getWorldPosition(camPos);
    bubble.getWorldPosition(bubblePos);

    if (camPos.distanceTo(bubblePos) < 0.3) {
      this.el.remove();
      popCount++;
      document.getElementById('counter').innerText =
        `割れた数：${popCount}`;
    }
  }
});

// シャボン玉をランダム生成
function createBubble() {
  const bubble = document.createElement('a-sphere');

  const x = (Math.random() - 0.5) * 2;
  const y = Math.random() * 1.5;
  const z = -1 - Math.random() * 2;

  bubble.setAttribute('position', `${x} ${y} ${z}`);
  bubble.setAttribute('radius', '0.15');
  bubble.setAttribute('color', '#88ccff');
  bubble.setAttribute('opacity', '0.6');
  bubble.setAttribute('bubble-near-pop', '');

  scene.appendChild(bubble);
}

// 最初に5個生成
for (let i = 0; i < 5; i++) {
  createBubble();
}
</script>

</body>
</html>
