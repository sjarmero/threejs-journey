<script setup lang="ts">
import GUI from 'lil-gui';
import * as THREE from 'three';
import { WebGLRenderer } from 'three';
import { GLTFLoader } from 'three/addons';
import { OrbitControls } from 'three/addons/controls/OrbitControls';
import { onMounted, ref } from 'vue';
import foxModelPath from '~/assets/models/Fox/glTF/Fox.gltf?url';

THREE.ColorManagement.enabled = true;

const gui = new GUI();

let width = window.innerWidth;
let height = window.innerHeight;

const scene = new THREE.Scene();

const gltfLoader = new GLTFLoader();

// const duckModel = await gltfLoader.loadAsync(duckModelPath);
// const duckObject = duckModel.scene.children[0];
// scene.add(duckObject);

// const flightHelmetModel = await gltfLoader.loadAsync(flightHelmetPath);
// scene.add(...flightHelmetModel.scene.children);

const foxModel = await gltfLoader.loadAsync(foxModelPath);
foxModel.scene.scale.setScalar(0.025);
scene.add(foxModel.scene);

const mixer = new THREE.AnimationMixer(foxModel.scene);
const action = mixer.clipAction(foxModel.animations[1]);
action.play();


/**
 * Floor
 */
const floor = new THREE.Mesh(
  new THREE.PlaneGeometry(10, 10),
  new THREE.MeshStandardMaterial({
    color: '#444444',
    metalness: 0,
    roughness: 0.5
  })
);
floor.receiveShadow = true;
floor.rotation.x = - Math.PI * 0.5;
scene.add(floor);

/**
 * Lights
 */
const ambientLight = new THREE.AmbientLight(0xffffff, 2.4);
scene.add(ambientLight);

const directionalLight = new THREE.DirectionalLight(0xffffff, 1.8);
directionalLight.castShadow = true;
directionalLight.shadow.mapSize.set(1024, 1024);
directionalLight.shadow.camera.far = 15;
directionalLight.shadow.camera.left = - 7;
directionalLight.shadow.camera.top = 7;
directionalLight.shadow.camera.right = 7;
directionalLight.shadow.camera.bottom = - 7;
directionalLight.position.set(5, 5, 5);
scene.add(directionalLight);

/**
 * Camera setup
 */

const aspectRatio = width / height;
const camera = new THREE.PerspectiveCamera(75, aspectRatio);
camera.position.set(2, 2, 2);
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
  mixer.update(timer.getDelta());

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
