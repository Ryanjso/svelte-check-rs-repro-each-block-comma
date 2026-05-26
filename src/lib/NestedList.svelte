<script lang="ts">
  interface Group { name: string; items: string[]; }
  let { groups }: { groups: Group[] } = $props();
</script>

{#each groups as group}
  <h3>{group.name}</h3>
  {#each group.items as item}
    <p>{item}</p>
  {/each}
{/each}
