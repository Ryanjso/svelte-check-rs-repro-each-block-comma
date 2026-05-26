<script lang="ts">
  let { count = 4 }: { count?: number } = $props();
</script>

{#each { length: count } as _, i}
  <div class="skeleton-item">Loading {i}...</div>
{/each}
