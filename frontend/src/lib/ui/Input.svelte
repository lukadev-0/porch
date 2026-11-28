<script lang="ts">
  import type { FullAutoFill, HTMLInputTypeAttribute } from "svelte/elements";

  type Props = {
    name: string;
    type?: HTMLInputTypeAttribute;
    required?: boolean;
    autocomplete?: FullAutoFill;
    autofocus?: boolean;
  };

  const { ...props }: Props = $props();
</script>

<input data-porch-component="Input" {...props} />

<style>
  @layer component {
    input {
      display: block;
      width: 100%;
      padding: 0 0.75rem;
      height: 2.25rem;
      border-radius: var(--border-radius);
      background-color: var(--field-background-color);
      border: 1px solid var(--field-outline-color);
      outline: 12px solid transparent;
      font-size: var(--font-sm-size);
      box-shadow: var(--shadow-drop-sm);

      &:hover {
        border-color: var(--field-hovered-outline-color);
      }

      &:focus {
        outline: 3px solid var(--field-focused-ring);
        border-color: var(--field-focused-outline-color);
        transition: outline var(--transition-duration);
      }
    }
  }
</style>
