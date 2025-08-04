<script setup>
import { ref } from "vue";

const count = ref("1234");
</script>

<template>
  <p>Сообщение: {{ count }}</p>
</template>
