<script setup>
const pivotToolUrl = new URL('/pivot_tool.html', import.meta.url).href
</script>

<template>
  <iframe
    :src="pivotToolUrl"
    style="width:100%;height:100%;border:none;display:block"
  ></iframe>
</template>
