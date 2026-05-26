<script lang="ts">
  import Skeleton from "$lib/Skeleton.svelte";
</script>

<Skeleton count={3} />

{#each { length: 4 } as _}
  <div>placeholder</div>
{/each}
