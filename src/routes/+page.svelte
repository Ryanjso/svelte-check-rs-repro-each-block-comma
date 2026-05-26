<script lang="ts">
  import List from "$lib/List.svelte";
  import NestedList from "$lib/NestedList.svelte";
  import DerivedList from "$lib/DerivedList.svelte";
</script>

<List items={[{id: "1", name: "Alice"}, {id: "2", name: "Bob"}]} />
<NestedList groups={[{name: "A", items: ["x", "y"]}]} />
<DerivedList />
