<script setup lang="ts">
import GUI from 'lil-gui';
import * as THREE from 'three';
import { WebGLRenderer } from 'three';
import { OrbitControls } from 'three/addons/controls/OrbitControls';
import { onMounted, ref } from 'vue';
import waterFragment from '~/src/shaders/water/fragment.glsl';
import waterVertex from '~/src/shaders/water/vertex.glsl';

const gui = new GUI();
const debugObject = {
  depthColor: '#186691',
  surfaceColor: '#9bd8ff'
};

let width = window.innerWidth;
let height = window.innerHeight;

const scene = new THREE.Scene();

const waterGeometry = new THREE.PlaneGeometry(2, 2, 512, 512);

const waterMaterial = new THREE.ShaderMaterial({
  vertexShader: waterVertex,
  fragmentShader: waterFragment,
  uniforms: {
    uTime: new THREE.Uniform(0),
    uBigWavesElevation: new THREE.Uniform(0.2),
    uBigWavesFrequency: new THREE.Uniform(new THREE.Vector2(4, 1.5)),
    uBigWavesSpeed: new THREE.Uniform(0.75),
    uDepthColor: new THREE.Uniform(new THREE.Color(debugObject.depthColor)),
    uSurfaceColor: new THREE.Uniform(new THREE.Color(debugObject.surfaceColor)),
    uColorOffset: new THREE.Uniform(0.08),
    uColorMultiplier: new THREE.Uniform(5),
  }
});

gui.add(waterMaterial.uniforms.uBigWavesElevation, 'value').min(0).max(1).step(0.001).name('uBigWavesElevation');
gui.add(waterMaterial.uniforms.uBigWavesFrequency.value, 'x').min(0).max(10).step(0.001).name('uBigWavesFrequencyX');
gui.add(waterMaterial.uniforms.uBigWavesFrequency.value, 'y').min(0).max(10).step(0.001).name('uBigWavesFrequencyY');
gui.add(waterMaterial.uniforms.uBigWavesSpeed, 'value').min(0).max(4).step(0.001).name('uBigWavesFrequencySpeed');

gui.addColor(debugObject, 'depthColor');
gui.addColor(debugObject, 'surfaceColor');

gui.add(waterMaterial.uniforms.uColorOffset, 'value').min(0).max(2).step(0.001).name('uColorOffset');
gui.add(waterMaterial.uniforms.uColorMultiplier, 'value').min(0).max(5).step(0.001).name('uColorMultiplier');

gui.onFinishChange(() => {
  waterMaterial.uniforms.uDepthColor.value = new THREE.Color(debugObject.depthColor);
  waterMaterial.uniforms.uSurfaceColor.value = new THREE.Color(debugObject.surfaceColor);
});

const water = new THREE.Mesh(waterGeometry, waterMaterial);
water.rotation.x = -Math.PI * 0.5;
scene.add(water);

/**
 * Camera setup
 */

const aspectRatio = width / height;
const camera = new THREE.PerspectiveCamera(75, aspectRatio);
camera.position.set(1, 3, 3);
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

  waterMaterial.uniforms.uTime.value = timer.getElapsed();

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
