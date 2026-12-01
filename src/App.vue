<script setup lang="ts">
import { onMounted, watch } from "vue";
import { useRoute, useRouter } from "vue-router";
import Development from "./components/TheDevRouter.vue";
import TheToaster from "./components/TheToaster.vue";
import BaseSuspense from "./components/base/BaseSuspense.vue";
import { useBus } from "./composables/useBus";

const isDev = import.meta.env.DEV;

const route = useRoute();
const router = useRouter();
const bus = useBus();

// Subscribe after the toaster mounts, and consume the marker so reloads stay quiet.
onMounted(() => {
  watch(
    () => route.query.login_error,
    (error) => {
      if (error !== "1") return;
      bus.emit({ type: "error", title: "Login failed" });
      const { login_error, ...query } = route.query;
      void router.replace({ path: route.path, query, hash: route.hash });
    },
    { immediate: true }
  );
});
</script>

<template>
  <div class="min-h-[100dvh] flex flex-col items-center">
    <TheToaster />

    <RouterView v-slot="{ Component }">
      <BaseSuspense>
        <component :is="Component" />
      </BaseSuspense>
    </RouterView>

    <Development v-if="isDev" />
  </div>
</template>
