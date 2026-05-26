<script lang="ts">
  let count = $state(3);
  let items = $derived(Array.from({ length: count }, (_, i) => ({ id: String(i), label: `Item ${i}` })));
</script>

{#each items as item (item.id)}
  <p>{item.label}</p>
{/each}
