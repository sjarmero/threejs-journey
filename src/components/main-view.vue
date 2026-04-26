<script setup lang="ts">
import gsap from 'gsap';
import GUI from 'lil-gui';
import * as THREE from 'three';
import { WebGLRenderer } from 'three';
import { onMounted, ref } from 'vue';
import gradientTextureFile from '~/assets/gradients/3.jpg';

const gui = new GUI();

const parameters = {
  materialColor: '#ffeded',
  particleCount: 200,
};

gui.addColor(parameters, 'materialColor');
gui.onChange(()=> {
  material.color.set(parameters.materialColor);
  particles.material.color.set(parameters.materialColor);
});

let width = window.innerWidth;
let height = window.innerHeight;


const scene = new THREE.Scene();

const textureLoader = new THREE.TextureLoader();
const gradientTexture = textureLoader.load(gradientTextureFile);
gradientTexture.magFilter = THREE.NearestFilter;

const material = new THREE.MeshToonMaterial({
  color: parameters.materialColor,
  gradientMap: gradientTexture,
});

const meshes = [
  new THREE.Mesh(
    new THREE.TorusGeometry(1, 0.4, 16, 60),
    material
  ),
  new THREE.Mesh(
    new THREE.ConeGeometry(1, 2, 32),
    material
  ),
  new THREE.Mesh(
    new THREE.TorusKnotGeometry(0.8, 0.35, 100, 16),
    material
  )
];

const distance = 5;
meshes[1].position.y = -distance * 1;
meshes[2].position.y = -distance * 2;

meshes[0].position.x = 2;
meshes[1].position.x = -2;
meshes[2].position.x = 2;

scene.add(...meshes);

const directionalLight = new THREE.DirectionalLight('#ffffff', 3);
directionalLight.position.set(1, 1, 0);
scene.add(directionalLight);

const positions = new Float32Array(parameters.particleCount * 3);
for (let i = 0; i < parameters.particleCount; i++) {
  const attrIndex = i * 3;

  positions[attrIndex] = (Math.random() - 0.5) * 10;
  positions[attrIndex + 1] = (distance * 0.5) - (Math.random() * distance * meshes.length);
  positions[attrIndex + 2] = (Math.random() - 0.5) * 10;
}

const particlesGeometry = new THREE.BufferGeometry();
particlesGeometry.setAttribute('position', new THREE.BufferAttribute(positions, 3));

const particlesMaterial = new THREE.PointsMaterial({
  color: parameters.materialColor,
  sizeAttenuation: true,
  size: 0.03,
});

const particles = new THREE.Points(particlesGeometry, particlesMaterial);
scene.add(particles);

/**
 * Camera setup
 */

const aspectRatio = width / height;
const camera = new THREE.PerspectiveCamera(45, aspectRatio);
camera.position.z = 5;
scene.add(camera);

const canvas = ref<HTMLCanvasElement | null>(null);
let renderer: WebGLRenderer;

let scrollY = 0;
let currentSection = 0;
let cursor = {
  x: 0,
  y: 0,
};

onMounted(() => {
  if (canvas.value) {
    renderer = new THREE.WebGLRenderer({
      canvas: canvas.value,
      alpha: true,
    });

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

    window.addEventListener('scroll', () => {
      scrollY = window.scrollY;

      const newSection = Math.round(scrollY / window.innerHeight);
      if (newSection !== currentSection) {
        currentSection = newSection;
        gsap.to(meshes[currentSection].rotation, {
          duration: 1.5,
          ease: 'power2.inOut',
          x: '+=6',
          y: '+=3',
        });
      }
    });

    window.addEventListener('mousemove', (e) => {
      cursor.x = (e.clientX / window.innerWidth) - 0.5;
      cursor.y = (e.clientY / window.innerHeight) - 0.5;
    });
  }
});

const timer = new THREE.Timer();
function tick() {
  timer.update();

  for (const mesh of meshes) {
    mesh.rotation.x += (0.1 * timer.getDelta()) % (2 * Math.PI);
    mesh.rotation.y += (0.12 * timer.getDelta()) % (2 * Math.PI);
  }

  const scrollYOffset = (scrollY / window.innerHeight) * -distance;

  const parallaxX = (cursor.x - camera.position.x) * timer.getDelta() * 5;
  const parallaxY = -(cursor.y - camera.position.y) * timer.getDelta() * 5;

  camera.position.x = parallaxX;
  camera.position.y = parallaxY + scrollYOffset;

  renderer.render(scene, camera);
  requestAnimationFrame(tick);
}
</script>
<template>
  <div>
    <div class="canvasContainer">
      <canvas ref="canvas" />
    </div>

    <div class="page">
      <p>Home</p>
      <p>Section 1</p>
      <p>Section 2</p>
    </div>
  </div>
</template>
<style lang="scss" scoped>
.canvasContainer {
  position: fixed;
  top: 0;
  left: 0;

  canvas {
    outline: none;
    background-color: transparent;
  }
}

.page {
  position: relative;

  p {
    margin: 0;
    color: #fff;
    height: 100vh;
    font-size: 64px;
    font-weight: semibold;
    display: flex;
    align-items: center;
    justify-content: center;
  }
}
</style>
