<script setup>
// Pointer listeners are never removed: count a three object's `click` listeners after
// (1) remounting a <primitive> that shows the same object, and (2) swapping a mesh's @click handler.
// Each count should stay at 1.
import { ref, shallowRef } from "vue";
import { TresCanvas } from "@tresjs/core";
import Holder from "./Holder.vue";
import { BoxGeometry, Mesh, MeshNormalMaterial } from "three";

const shared = new Mesh(new BoxGeometry(), new MeshNormalMaterial());
shared.position.x = -1;
const shown = ref(true);
const remounts = ref(0);
async function remount() {
  shown.value = false;
  await new Promise((r) => setTimeout(r, 50));
  shown.value = true;
  remounts.value++;
}

const swapped = shallowRef();
const useA = ref(true);
const swaps = ref(0);
const onA = () => console.log("A");
const onB = () => console.log("B");
function swap() {
  useA.value = !useA.value;
  swaps.value++;
}

const count = (object) => object?._listeners?.click?.length ?? 0;
const primitiveListeners = ref(0);
const swappedListeners = ref(0);
function measure() {
  primitiveListeners.value = count(shared);
  swappedListeners.value = count(swapped.value);
}
</script>

<template>
  <div style="font: 14px sans-serif; padding: 8px">
    <button id="remount" @click="remount">Remount the primitive</button>
    <button id="swap" @click="swap">Swap the mesh's handler</button>
    <button id="measure" @click="measure">Count listeners</button>
    <p id="result">
      Primitive remounted {{ remounts }}×: {{ primitiveListeners }} click listener(s) on the object (expected 1).<br />
      Handler swapped {{ swaps }}×: {{ swappedListeners }} click listener(s) on the mesh (expected 1).
    </p>
  </div>
  <div style="height: 300px">
    <TresCanvas>
      <TresPerspectiveCamera :position="[3, 3, 3]" :look-at="[0, 0, 0]" />
      <Holder v-if="shown" :object="shared" />
      <TresMesh ref="swapped" :position="[1, 0, 0]" :onClick="useA ? onA : onB">
        <TresBoxGeometry />
        <TresMeshNormalMaterial />
      </TresMesh>
    </TresCanvas>
  </div>
</template>
