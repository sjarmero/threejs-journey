<script setup lang="ts">
import CANNON from 'cannon';
import GUI from 'lil-gui';
import * as THREE from 'three';
import { WebGLRenderer } from 'three';
import { OrbitControls } from 'three/addons/controls/OrbitControls';
import { onMounted, ref } from 'vue';
import hitSoundPath from '~/assets/sounds/hit.mp3';

const gui = new GUI();
const debugObject = {
  createSphere() {
    createSphere(0.5 + (1 * Math.random()), new THREE.Vector3(
      (Math.random() - 0.5) * 3,
      3,
      (Math.random() - 0.5) * 3
    ));
  },
  createBox() {
    createBox(Math.random(), Math.random(), Math.random(), new THREE.Vector3(
      (Math.random() - 0.5) * 3,
      3,
      (Math.random() - 0.5) * 3
    ));
  },
  reset() {
    let object = objectsToUpdate.shift();
    while (object) {
      object.body.removeEventListener('collision', playHitSound);
      world.remove(object.body);
      scene.remove(object.mesh);

      object = objectsToUpdate.shift();
    }
  }
};

gui.add(debugObject, 'createSphere');
gui.add(debugObject, 'createBox');
gui.add(debugObject, 'reset');

let width = window.innerWidth;
let height = window.innerHeight;

const scene = new THREE.Scene();

const cubeTextureLoader = new THREE.CubeTextureLoader();

const environmentMapTexture = cubeTextureLoader.load([
  '/textures/environmentMaps/0/px.png',
  '/textures/environmentMaps/0/nx.png',
  '/textures/environmentMaps/0/py.png',
  '/textures/environmentMaps/0/ny.png',
  '/textures/environmentMaps/0/pz.png',
  '/textures/environmentMaps/0/nz.png'
]);

const hitSound = new Audio(hitSoundPath);
function playHitSound(collision: CANNON.ICollisionEvent) {
  const collisionIntensity = collision.contact.getImpactVelocityAlongNormal();

  if (collisionIntensity > 1.5) {
    hitSound.volume = Math.random();
    hitSound.currentTime = 0;
    hitSound.play();
  }
}

/**
 * Physics
 */

const world = new CANNON.World();
world.gravity.set(0, -9.82, 0);
world.broadphase = new CANNON.SAPBroadphase(world);
world.allowSleep = true;

const defaultMaterial = new CANNON.Material('default');
const contactMaterial = new CANNON.ContactMaterial(defaultMaterial, defaultMaterial, {
  friction: 0.1,
  restitution: 0.7,
});
world.addContactMaterial(contactMaterial);

const floorShape = new CANNON.Plane();
const floorBody = new CANNON.Body({
  mass: 0,
  shape: floorShape,
  material: defaultMaterial,
});
floorBody.quaternion.setFromAxisAngle(new CANNON.Vec3(-1, 0, 0), Math.PI * 0.5);

world.addBody(floorBody);

/**
 * Floor
 */
const floor = new THREE.Mesh(
  new THREE.PlaneGeometry(10, 10),
  new THREE.MeshStandardMaterial({
    color: '#777777',
    metalness: 0.3,
    roughness: 0.4,
    envMap: environmentMapTexture,
    envMapIntensity: 0.5
  })
);
floor.receiveShadow = true;
floor.rotation.x = - Math.PI * 0.5;
scene.add(floor);

/**
 * Lights
 */
const ambientLight = new THREE.AmbientLight(0xffffff, 2.6);
scene.add(ambientLight);

const directionalLight = new THREE.DirectionalLight(0xffffff, 1);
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
camera.position.set(-3, 3, 5);
scene.add(camera);

const canvas = ref<HTMLCanvasElement | null>(null);
let renderer: WebGLRenderer;

const objectsToUpdate: Array<{body: CANNON.Body, mesh: THREE.Mesh}> = [];

const sphereMaterial = new THREE.MeshStandardMaterial({
  metalness: 0.3,
  roughness: 0.4,
  envMap: environmentMapTexture,
});

const sphereGeometry = new THREE.SphereGeometry(1, 20, 20);

function createSphere(radius: number, position: THREE.Vector3) {
  const mesh = new THREE.Mesh(
    sphereGeometry,
    sphereMaterial,
  );

  mesh.scale.setScalar(radius);
  mesh.castShadow = true;
  mesh.position.copy(position);
  scene.add(mesh);

  const shape = new CANNON.Sphere(radius);
  const body = new CANNON.Body({
    shape,
    mass: 1,
    material: defaultMaterial,
  });
  body.position.copy(new CANNON.Vec3(position.x, position.y, position.z));
  body.addEventListener('collide', playHitSound);
  world.addBody(body);

  objectsToUpdate.push({ body, mesh });
}

const boxMaterial = new THREE.MeshStandardMaterial({
  metalness: 0.3,
  roughness: 0.4,
  envMap: environmentMapTexture,
});

const boxGeometry = new THREE.BoxGeometry(1, 1, 1);

function createBox(width: number, height: number, depth: number, position: THREE.Vector3) {
  const mesh = new THREE.Mesh(
    boxGeometry,
    boxMaterial,
  );

  mesh.scale.set(width, height, depth);
  mesh.castShadow = true;
  mesh.position.copy(position);
  scene.add(mesh);

  const shape = new CANNON.Box(new CANNON.Vec3(width * 0.5, height * 0.5, depth * 0.5));
  const body = new CANNON.Body({
    shape,
    mass: 1,
    material: defaultMaterial,
  });
  body.position.copy(new CANNON.Vec3(position.x, position.y, position.z));
  body.addEventListener('collide', playHitSound);
  world.addBody(body);

  objectsToUpdate.push({ body, mesh });
}

createSphere(0.5, new THREE.Vector3(0, 3, 0));

onMounted(() => {
  if (canvas.value) {
    renderer = new THREE.WebGLRenderer({
      canvas: canvas.value,
    });

    renderer.shadowMap.enabled = true;
    renderer.shadowMap.type = THREE.PCFShadowMap;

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

  world.step(1 / 60, timer.getDelta(), 3);

  for (const { mesh, body } of objectsToUpdate) {
    mesh.position.copy(body.position);
    mesh.quaternion.copy(body.quaternion);
  }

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
