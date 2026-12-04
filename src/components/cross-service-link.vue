<script setup lang="ts">
import { onWidgetEvent } from "@/utils/analytics";
import { useScriptTag } from "@vueuse/core";

useScriptTag("https://cross-service-link.vercel.app/loader.js", () =>
  window.CrossServiceLink?.init({
    theme: "inherit",
    scrollLock: false,
    onEvent: onWidgetEvent,
  }),
);
</script>

<template>
  <div style="display: none"></div>
</template>
