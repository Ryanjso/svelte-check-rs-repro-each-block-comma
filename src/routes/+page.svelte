<script lang="ts">
  import Skeleton from "$lib/Skeleton.svelte";
</script>

<Skeleton count={3} />

{#each { length: 4 }, i}
  <div>placeholder {i}</div>
{/each}
