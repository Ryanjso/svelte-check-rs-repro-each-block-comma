<script lang="ts">
  interface Item { id: string; name: string; }
  let { items }: { items: Item[] } = $props();
  let filtered = $derived(items.filter(i => i.name.length > 3));
  let entries = $derived(Object.entries(items[0] ?? {}));
</script>

{#each items as item (item.id)}
  <p>{item.name}</p>
{/each}

{#each filtered as item (item.id)}
  <p>{item.name}</p>
{/each}

{#each entries as [key, value]}
  <p>{key}: {value}</p>
{/each}
