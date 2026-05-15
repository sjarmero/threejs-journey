<script setup lang="ts">
import GUI from 'lil-gui';
import * as THREE from 'three';
import { WebGLRenderer } from 'three';
import { OrbitControls } from 'three/addons/controls/OrbitControls';
import { GLTFLoader } from 'three/examples/jsm/Addons.js';
import { onMounted, ref } from 'vue';
import duckModelPath from '~/assets/models/Duck/glTF-Binary/Duck.glb?url';

const gui = new GUI();

let width = window.innerWidth;
let height = window.innerHeight;

const scene = new THREE.Scene();

/**
 * Camera setup
 */

const aspectRatio = width / height;
const camera = new THREE.PerspectiveCamera(75, aspectRatio);
camera.position.set(1, 1, 5);
scene.add(camera);

/**
 * Models
 */
const gltfLoader = new GLTFLoader();
const duckModel = await gltfLoader.loadAsync(duckModelPath);
duckModel.scene.position.y = -1.2;
scene.add(duckModel.scene);

const ambientLight = new THREE.AmbientLight('#ffffff', 0.9);
scene.add(ambientLight);

const directionalLight = new THREE.DirectionalLight('#ffffff', 2.1);
directionalLight.position.set(1, 2, 3);
scene.add(directionalLight);

/**
 * Objects
 */
const object1 = new THREE.Mesh(
  new THREE.SphereGeometry(0.5, 16, 16),
  new THREE.MeshBasicMaterial({ color: '#ff0000' })
);
object1.position.x = - 2;

const object2 = new THREE.Mesh(
  new THREE.SphereGeometry(0.5, 16, 16),
  new THREE.MeshBasicMaterial({ color: '#ff0000' })
);

const object3 = new THREE.Mesh(
  new THREE.SphereGeometry(0.5, 16, 16),
  new THREE.MeshBasicMaterial({ color: '#ff0000' })
);
object3.position.x = 2;

scene.add(object1, object2, object3);

const canvas = ref<HTMLCanvasElement | null>(null);
let renderer: WebGLRenderer;

const mouse = new THREE.Vector2();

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

    window.addEventListener('mousemove', (event) => {
      mouse.x = (event.clientX / width) * 2 - 1;
      mouse.y = -((event.clientY / height) * 2 - 1);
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

/**
 * Raycaster
 */

const objects = [object1, object2, object3];

const raycaster = new THREE.Raycaster();
raycaster.set(
  new THREE.Vector3(-3, 0, 0),
  new THREE.Vector3(1, 0, 0).normalize()
);

const timer = new THREE.Timer();
let previousDuckIntersect: THREE.Intersection[] | null = null;

function tick() {
  timer.update();

  raycaster.setFromCamera(mouse, camera);

  objects.forEach((object, i) => {
    object.position.y = Math.sin(timer.getElapsed() * 0.5 * (i + 1)) * 1.5;
  });

  const intersects = raycaster.intersectObjects<THREE.Mesh<THREE.BufferGeometry, THREE.MeshStandardMaterial>>(objects);

  for (const object of objects) {
    object.material.color.set('#ff0000');
  }

  for (const intersect of intersects) {
    intersect.object.material.color.set('#0000ff');
  }

  const duckIntersect = raycaster.intersectObject<THREE.Mesh<THREE.BufferGeometry, THREE.MeshStandardMaterial>>(duckModel.scene);
  if (duckIntersect.length) {
    duckModel.scene.scale.setScalar(1.5);
  } else if (previousDuckIntersect) {
    duckModel.scene.scale.setScalar(1);
  }

  previousDuckIntersect = duckIntersect;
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
