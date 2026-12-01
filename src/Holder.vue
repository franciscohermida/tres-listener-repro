<script setup>
// A component showing an object it doesn't own, with its own click handler (a new closure per mount).
defineProps({ object: Object });
const mountedAt = Date.now();
const onClick = () => console.log("clicked, holder mounted at", mountedAt);
</script>

<template>
  <primitive :object="object" @click="onClick" />
</template>
