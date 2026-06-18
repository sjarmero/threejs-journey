<script setup lang="ts">
import GUI from 'lil-gui';
import * as THREE from 'three';
import { CubeTextureLoader, Mesh, MeshStandardMaterial, TorusKnotGeometry, WebGLRenderer } from 'three';
import { OrbitControls } from 'three/addons/controls/OrbitControls';
import { GLTFLoader, HDRLoader } from 'three/examples/jsm/Addons.js';
import { onMounted, ref } from 'vue';
import environmentMapUrl from '~/assets/environmentMaps/blockadesLabsSkybox/interior_views_cozy_wood_cabin_with_cauldron_and_p.jpg?url';
import helmetModelUrl from '~/assets/models/FlightHelmet/glTF/FlightHelmet.gltf?url';

const gui = new GUI();

let width = window.innerWidth;
let height = window.innerHeight;

const gltfLoader = new GLTFLoader();
const cubeTextureLoader = new CubeTextureLoader();
const hdrLoader = new HDRLoader();

const scene = new THREE.Scene();

/**
 * Camera setup
 */

const aspectRatio = width / height;
const camera = new THREE.PerspectiveCamera(75, aspectRatio);
camera.position.set(0, 0, 15);
camera.layers.enable(1);
scene.add(camera);

/**
 * Models
 */

const helmetModel = await gltfLoader.loadAsync(helmetModelUrl);
helmetModel.scene.scale.setScalar(10);
scene.add(helmetModel.scene);

/**
 * Environment maps
 */

/*const environmentMap = await cubeTextureLoader.loadAsync([
  environmentMap0px,
  environmentMap0nx,
  environmentMap0py,
  environmentMap0ny,
  environmentMap0pz,
  environmentMap0nz
]);

const hdrEnvironmentMap = await hdrLoader.loadAsync(hdrEnvironmentMapUrl);
hdrEnvironmentMap.mapping = THREE.EquirectangularReflectionMapping;

scene.background = hdrEnvironmentMap;
scene.backgroundBlurriness = 0.1;
scene.backgroundIntensity = 2;

scene.environment = hdrEnvironmentMap;
scene.environmentIntensity = 4;

gui.add(scene, 'environmentIntensity').min(0).max(10).step(0.001);
gui.add(scene, 'backgroundBlurriness').min(0).max(1).step(0.001);
gui.add(scene, 'backgroundIntensity').min(0).max(10).step(0.001);

gui.add(scene.backgroundRotation, 'y').min(0).max(2 * Math.PI).step(0.001).name('backgroundRotation');
gui.add(scene.environmentRotation, 'y').min(0).max(2 * Math.PI).step(0.001).name('environmentRotation');

// Ground env map

const groundEnvironmentMap = await hdrLoader.loadAsync(groundEnvironmentMapUrl);
groundEnvironmentMap.mapping = THREE.EquirectangularReflectionMapping;

scene.environment = groundEnvironmentMap;

const skybox = new GroundedSkybox(groundEnvironmentMap, 15, 70);
scene.add(skybox);*/

/**
 * Real-time environment map
 */
const textureLoader = new THREE.TextureLoader();
const environmentMap = await textureLoader.loadAsync(environmentMapUrl);
environmentMap.mapping = THREE.EquirectangularReflectionMapping;
environmentMap.colorSpace = THREE.SRGBColorSpace;

scene.background = environmentMap;

// Holy donut

const holyDonut = new THREE.Mesh(
  new THREE.TorusGeometry(8, 0.5),
  new THREE.MeshBasicMaterial({color: new THREE.Color(10, 4, 2)})
);
holyDonut.layers.set(1);
holyDonut.position.y = 3.5;
scene.add(holyDonut);

// Cube render target

const cubeRenderTarget = new THREE.WebGLCubeRenderTarget(64, {
  type: THREE.HalfFloatType
});

scene.environment = cubeRenderTarget.texture;

// Cube camera

const cubeCamera = new THREE.CubeCamera(0.1, 100, cubeRenderTarget);
cubeCamera.layers.set(1);

/**
 * Torus
 */

const torusKnot = new Mesh(
  new TorusKnotGeometry(1, 0.4, 100, 16),
  new MeshStandardMaterial({
    roughness: 0.3,
    metalness: 1,
    color: 0xaaaaaa
  })
);

torusKnot.position.set(-4, 4, 0);

scene.add(torusKnot);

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

  holyDonut.rotation.x = Math.sin(timer.getElapsed() % (2 * Math.PI)) * 2;
  cubeCamera.update(renderer, scene);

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
