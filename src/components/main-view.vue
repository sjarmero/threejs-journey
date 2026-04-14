<script setup lang="ts">
import GUI from 'lil-gui';
import * as THREE from 'three';
import { WebGLRenderer } from 'three';
import { OrbitControls } from 'three/addons/controls/OrbitControls';
import { onMounted, ref } from 'vue';

const gui = new GUI();

let width = window.innerWidth;
let height = window.innerHeight;

const scene = new THREE.Scene();

const galaxySettings = {
  particlesCount: 100_000,
  particleSize: 0.01,
  radius: 5,
  branches: 3,
  spin: 1,
  randomness: 0.2,
  randomnessPower: 3,
  insideColor: '#ff6030',
  outsideColor: '#1b3984',
};

gui.add(galaxySettings, 'particlesCount').min(100).max(1000000).step(100);
gui.add(galaxySettings, 'particleSize').min(0.001).max(0.1).step(0.001);
gui.add(galaxySettings, 'radius').min(0.01).max(20).step(0.01);
gui.add(galaxySettings, 'branches').min(2).max(20).step(1);
gui.add(galaxySettings, 'spin').min(-5).max(5).step(0.001);
gui.add(galaxySettings, 'randomness').min(0).max(2).step(0.001);
gui.add(galaxySettings, 'randomnessPower').min(1).max(10).step(0.001);
gui.addColor(galaxySettings, 'insideColor');
gui.addColor(galaxySettings, 'outsideColor');

gui.onChange(generateGalaxy);

/**
 * Galaxy
 */

let galaxyGeometry: THREE.BufferGeometry;
let galaxyMaterial: THREE.PointsMaterial;
let galaxy: THREE.Points;

function createGalaxyPoints() {
  galaxyGeometry?.dispose();
  galaxyMaterial?.dispose();
  scene.remove(galaxy);

  galaxyGeometry = new THREE.BufferGeometry();
  galaxyMaterial = new THREE.PointsMaterial({
    size: galaxySettings.particleSize,
    sizeAttenuation: true,
    depthWrite: false,
    blending: THREE.AdditiveBlending,
    vertexColors: true,
  });

  galaxy = new THREE.Points(galaxyGeometry, galaxyMaterial);
  scene.add(galaxy);
}

function getRandom() {
  return Math.pow(Math.random(), galaxySettings.randomnessPower) * (Math.random() > 0.5 ? 1 : -1);
}

function generateParticles() {
  const branchRadians = (2 * Math.PI) / galaxySettings.branches;
  const insideColor = new THREE.Color(galaxySettings.insideColor);
  const outsideColor = new THREE.Color(galaxySettings.outsideColor);

  const positions = new Float32Array(galaxySettings.particlesCount * 3);
  const colors = new Float32Array(galaxySettings.particlesCount * 3);

  for (let i = 0; i < galaxySettings.particlesCount; i++) {
    const particleRadius = galaxySettings.radius * Math.random();
    const branch = (i % galaxySettings.branches);
    const particleBranchAngle = branch * branchRadians;
    const particleSpinAngle = particleRadius * galaxySettings.spin;

    const attributeIndex = i * 3;
    positions[attributeIndex] = (Math.cos(particleBranchAngle + particleSpinAngle) * particleRadius) + getRandom();
    positions[attributeIndex + 1] = getRandom();
    positions[attributeIndex + 2] = (Math.sin(particleBranchAngle + particleSpinAngle) * particleRadius) + getRandom();

    const mixedColor = insideColor.clone().lerp(outsideColor, particleRadius / galaxySettings.radius);
    colors[attributeIndex] = mixedColor.r;
    colors[attributeIndex + 1] = mixedColor.g;
    colors[attributeIndex + 2] = mixedColor.b;
  }

  galaxyGeometry.setAttribute('position', new THREE.BufferAttribute(positions, 3));
  galaxyGeometry.setAttribute('color', new THREE.BufferAttribute(colors, 3));
}

function generateGalaxy() {
  createGalaxyPoints();
  generateParticles();
}

generateGalaxy();

/**
 * Camera setup
 */

const aspectRatio = width / height;
const camera = new THREE.PerspectiveCamera(75, aspectRatio);
camera.position.set(0, 3, 8);
scene.add(camera);

const canvas = ref<HTMLCanvasElement | null>(null);
let renderer: WebGLRenderer;

onMounted(() => {
  if (canvas.value) {
    renderer = new THREE.WebGLRenderer({
      canvas: canvas.value,
    });

    new OrbitControls(camera, canvas.value);

    renderer.setSize(width, height);
    renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
    renderer.render(scene, camera);

    tick();

    window.addEventListener('resize', () => {
      width = window.innerWidth;
      height = window.innerHeight;
      renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
      camera.aspect = width / height;
      camera.updateProjectionMatrix();
      renderer.setSize(width, height);
      renderer.render(scene, camera);
    });

    canvas.value.addEventListener('dblclick', () => {
      if (document.fullscreenElement) {
        document.exitFullscreen();
      } else {
        canvas.value?.requestFullscreen();
      }
    });
  }
});

const timer = new THREE.Timer();
function tick() {
  timer.update();

  renderer.render(scene, camera);
  requestAnimationFrame(tick);
}
</script>
<template>
  <div>
    <canvas
      ref="canvas"
      class="webgl"
    />
  </div>
</template>
<style lang="scss" scoped>
.webgl {
  outline: none;
}
</style>
