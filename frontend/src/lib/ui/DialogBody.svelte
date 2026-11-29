<script lang="ts">
  import type { Snippet } from "svelte";

  type Props = { children: Snippet };

  let { children }: Props = $props();
</script>

<div data-porch-component="DialogBody">
  {@render children()}
</div>

<style>
  @layer component {
    div {
      padding: var(--dialog-padding);
    }
  }
</style>
