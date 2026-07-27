<script setup lang="ts">
import GUI from 'lil-gui';
import * as THREE from 'three';
import { DirectionalLight, Mesh, MeshStandardMaterial, PlaneGeometry, TextureLoader, WebGLRenderer } from 'three';
import { OrbitControls } from 'three/addons/controls/OrbitControls';
import { GLTFLoader, HDRLoader } from 'three/examples/jsm/Addons.js';
import { onMounted, ref } from 'vue';
import environmentMapUrl from '~/assets/environmentMaps/0/2k.hdr?url';
import modelUrl from '~/assets/models/FlightHelmet/glTF/FlightHelmet.gltf?url';
import castleBrickArmUrl from '~/assets/textures/castle_brick_broken_06/castle_brick_broken_06_arm_1k.jpg';
import castleBrickTextureUrl from '~/assets/textures/castle_brick_broken_06/castle_brick_broken_06_diff_1k.jpg';
import castleBrickNormalUrl from '~/assets/textures/castle_brick_broken_06/castle_brick_broken_06_nor_gl_1k.png';
import woodCabinetArmUrl from '~/assets/textures/wood_cabinet_worn_long/wood_cabinet_worn_long_arm_1k.jpg';
import woodCabinetTextureUrl from '~/assets/textures/wood_cabinet_worn_long/wood_cabinet_worn_long_diff_1k.jpg';
import woodCabinetNormalUrl from '~/assets/textures/wood_cabinet_worn_long/wood_cabinet_worn_long_nor_gl_1k.png';

const gui = new GUI();

let width = window.innerWidth;
let height = window.innerHeight;

const scene = new THREE.Scene();
scene.environmentIntensity = 1;

/**
 * Camera setup
 */

const aspectRatio = width / height;
const camera = new THREE.PerspectiveCamera(75, aspectRatio);
camera.position.set(0, 2, 15);
scene.add(camera);

/**
 * Loaders
 */
const hdrLoader = new HDRLoader();
const gltfLoader = new GLTFLoader();
const textureLoader = new TextureLoader();

/**
 * Environment map
 */
const environmentMap = await hdrLoader.loadAsync(environmentMapUrl);
environmentMap.mapping = THREE.EquirectangularReflectionMapping;

scene.background = environmentMap;
scene.environment = environmentMap;

/**
 * Model
 */
const model = await gltfLoader.loadAsync(modelUrl);
model.scene.scale.set(10, 10, 10);
scene.add(model.scene);

model.scene.traverse((child) =>{
  if (child instanceof Mesh && child.isMesh){
    child.castShadow = true;
  }
});

const woodCabinetTexture = await textureLoader.loadAsync(woodCabinetTextureUrl);
woodCabinetTexture.colorSpace = THREE.SRGBColorSpace;
const woodCabinetNormal = await textureLoader.loadAsync(woodCabinetNormalUrl);
const woodCabinetArm = await textureLoader.loadAsync(woodCabinetArmUrl);
const modelFloor = new Mesh(
  new PlaneGeometry(8, 8),
  new MeshStandardMaterial({
    map: woodCabinetTexture,
    aoMap: woodCabinetArm,
    roughnessMap: woodCabinetArm,
    metalnessMap: woodCabinetArm,
    normalMap: woodCabinetNormal
  })
);
modelFloor.rotation.set(-0.5 * Math.PI, 0, 0);
modelFloor.receiveShadow = true;
scene.add(modelFloor);

const castleBrickTexture = await textureLoader.loadAsync(castleBrickTextureUrl);
castleBrickTexture.colorSpace = THREE.SRGBColorSpace;
const castleBrickNormal = await textureLoader.loadAsync(castleBrickNormalUrl);
const castleBrickArm = await textureLoader.loadAsync(castleBrickArmUrl);
const modelWall = new Mesh(
  new PlaneGeometry(8, 8),
  new MeshStandardMaterial({
    map: castleBrickTexture,
    aoMap: castleBrickArm,
    roughnessMap: castleBrickArm,
    metalnessMap: castleBrickArm,
    normalMap: castleBrickNormal
  })
);
modelWall.position.set(0, 4, -4);
modelWall.receiveShadow = true;
scene.add(modelWall);

/** Light */
const directionalLight = new DirectionalLight('#ffffff', 6);
directionalLight.position.set(3, 7, 6);
directionalLight.castShadow = true;
directionalLight.shadow.camera.far = 15;
directionalLight.shadow.mapSize.set(1024, 1024);

directionalLight.target.position.set(-4, 6.5, 2.5);
directionalLight.target.updateMatrixWorld();

scene.add(directionalLight);

/*const directionalLightShadowHelper = new CameraHelper(directionalLight.shadow.camera);
scene.add(directionalLightShadowHelper);*/

gui.add(directionalLight, 'intensity').min(0).max(10).step(0.001).name('lightIntensity');
gui.add(directionalLight.position, 'x').min(-10).max(10).step(0.001).name('lightX');
gui.add(directionalLight.position, 'y').min(-10).max(10).step(0.001).name('lightY');
gui.add(directionalLight.position, 'z').min(-10).max(10).step(0.001).name('lightZ');
gui.add(directionalLight, 'castShadow');

const canvas = ref<HTMLCanvasElement | null>(null);
let renderer: WebGLRenderer;

onMounted(() => {
  if (canvas.value) {
    renderer = new THREE.WebGLRenderer({
      canvas: canvas.value,
      antialias: true,
    });

    new OrbitControls(camera, canvas.value);

    renderer.setSize(width, height);
    renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
    renderer.toneMapping = THREE.ReinhardToneMapping;
    renderer.toneMappingExposure = 3;
    renderer.shadowMap.enabled = true;
    renderer.shadowMap.type = THREE.PCFSoftShadowMap;
    renderer.render(scene, camera);

    gui.add(renderer, 'toneMapping', {
      No: THREE.NoToneMapping,
      Linear: THREE.LinearToneMapping,
      Reinhard: THREE.ReinhardToneMapping,
      Cineon: THREE.CineonToneMapping,
      ACESFilmic: THREE.ACESFilmicToneMapping
    });

    gui.add(renderer, 'toneMappingExposure').min(0).max(10).step(0.001);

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
