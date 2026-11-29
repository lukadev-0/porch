<script lang="ts" module>
  import { createContext, type Snippet } from "svelte";

  export const [getDialogId, setDialogId] = createContext<string>();
</script>

<script lang="ts">
  type Props = {
    open?: boolean;
    width?: string;
    children: Snippet;
  };

  let { open = $bindable(true), width = "30rem", children }: Props = $props();
  let dialogElement: HTMLDialogElement;

  const id = $props.id();
  setDialogId(id);

  $effect(() => {
    if (open) {
      dialogElement.showModal();
    } else {
      dialogElement.close();
    }
  });
</script>

<dialog
  data-porch-component="Dialog"
  style:width
  aria-labelledby="{id}-title"
  bind:this={dialogElement}
  onclose={() => (open = false)}
  closedby="any"
>
  {@render children()}
</dialog>

<style>
  @layer component {
    dialog {
      --dialog-padding: 1rem;
      position: fixed;
      inset: 0;
      margin: auto;
      border: 1px solid var(--color-border);
      background-color: var(--color-surface);
      border-radius: var(--border-radius-lg);
      padding: 0;
      box-shadow: var(--shadow-drop-lg);
      overscroll-behavior: none;
      opacity: 0;
      transform: scale(0.95);
      transition-behavior: allow-discrete;
      transition-property: opacity, display, overlay, transform;
      transition-duration: var(--transition-duration);

      &::backdrop {
        background-color: var(--color-scrim);
        overflow: hidden;
        overscroll-behavior: none;
        opacity: 0;
        transition-behavior: allow-discrete;
        transition-property: opacity, display, overlay;
        transition-duration: var(--transition-duration);
      }

      &[open] {
        opacity: 1;
        transform: scale(1);
        @starting-style {
          transform: scale(0.95);
          opacity: 0;
        }

        &::backdrop {
          opacity: 1;
          @starting-style {
            opacity: 0;
          }
        }
      }
    }
  }
</style>
