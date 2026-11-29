<script lang="ts">
  import type { Snippet } from "svelte";

  type Props = {
    children: Snippet;
  };

  let { children }: Props = $props();
</script>

<li data-porch-component="ListItem">
  {@render children()}
</li>

<style>
  @layer component {
    li {
      position: relative;
      padding-block: 0.75rem;
      padding-inline: 1rem;

      &:not(:last-of-type) {
        border-bottom: 1px solid var(--color-outline-overlay);
      }

      :global([data-list-action]) {
        text-decoration: none;
        color: var(--color-text);
        background: none;
        border: none;

        &::after {
          position: absolute;
          content: "";
          inset: 0;
        }

        &:hover::after {
          background-color: var(--color-outline-overlay);
        }
      }

      :global([data-list-action="primary"]) {
        color: var(--color-on-primary-container);
      }
    }
  }
</style>
