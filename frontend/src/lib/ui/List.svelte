<script lang="ts">
  import type { Snippet } from "svelte";

  type Props = {
    children: Snippet;
  };

  let { children }: Props = $props();
</script>

<ul data-porch-component="List">
  {@render children()}
</ul>

<style>
  @layer component {
    ul {
      background-color: var(--color-surface-secondary);
      border-radius: var(--border-radius);
      list-style: none;
      overflow: clip;
      font-size: var(--font-sm-size);
      line-height: var(--font-sm-line-height);
    }
  }
</style>
