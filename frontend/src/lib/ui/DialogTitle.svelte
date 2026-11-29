<script lang="ts">
  import type { Snippet } from "svelte";
  import { getDialogId } from "./Dialog.svelte";

  type Props = { children: Snippet };

  let { children }: Props = $props();

  const dialogId = getDialogId();
</script>

<h2 data-porch-component="DialogTitle" id="{dialogId}-title">
  {@render children()}
</h2>

<style>
  @layer component {
    h2 {
      font-weight: 500;
      padding-block-start: calc(var(--dialog-padding) - 0.25rem);
      padding-inline: var(--dialog-padding);
    }
  }
</style>
