<script lang="ts">
  import type { Snippet } from "svelte";

  type Props = { children: Snippet };

  let { children }: Props = $props();
</script>

<div data-porch-component="DialogFooter">
  {@render children()}
</div>

<style>
  @layer component {
    div {
      display: flex;
      align-items: center;
      justify-content: flex-end;
      gap: 0.75rem;
      padding: var(--dialog-padding);
      border-top: 1px solid var(--color-border);
      background-color: var(--color-surface-secondary);
    }
  }
</style>
