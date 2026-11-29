<script lang="ts">
  import Button from "#lib/ui/Button.svelte";
  import Field from "#lib/ui/Field.svelte";
  import Input from "#lib/ui/Input.svelte";
  import type { EventHandler } from "svelte/elements";
  import { createUser } from "#lib/client/sdk.gen.ts";
  import { invalidate } from "$app/navigation";
  import Meta from "#lib/Meta.svelte";
  import List from "#lib/ui/List.svelte";
  import ListItem from "#lib/ui/ListItem.svelte";
  import Dialog from "#lib/ui/Dialog.svelte";
  import DialogTitle from "#lib/ui/DialogTitle.svelte";
  import DialogBody from "#lib/ui/DialogBody.svelte";
  import DialogFooter from "#lib/ui/DialogFooter.svelte";

  const { data } = $props();

  let dialogOpen = $state(false);

  let creating = $state(false);
  let createError: string | undefined = $state(undefined);

  const handleCreateUserSubmit: EventHandler<SubmitEvent, HTMLFormElement> = async (event) => {
    event.preventDefault();

    const form = event.currentTarget;
    const formData = new FormData(form);
    const username = formData.get("username")?.toString() ?? "";
    const displayName = formData.get("display_name")?.toString() ?? "";

    creating = true;

    try {
      await createUser({
        body: {
          name: username,
          display_name: displayName,
        },
        throwOnError: true,
      });

      await invalidate("app:users");

      form.reset();
      dialogOpen = false;
    } catch (error) {
      console.error(error);
      createError = "Could not create user.";
    }

    creating = false;
  };
</script>

<Meta title="Users" />

<h1>Users</h1>

<List>
  {#each data.users as user}
    <ListItem>
      <h2>
        <a href="/users/{user.id}" data-list-action>@{user.name}</a>
        {#if user.is_admin}
          <div class="admin-badge">Admin</div>
        {/if}
      </h2>
      <div class="description">{user.display_name}</div>
    </ListItem>
  {/each}
  <ListItem>
    <button data-list-action="primary" onclick={() => (dialogOpen = true)}> + Add user </button>
  </ListItem>
</List>

<Dialog bind:open={dialogOpen}>
  <DialogTitle>Add a user</DialogTitle>
  <form onsubmit={handleCreateUserSubmit}>
    <DialogBody>
      <Field label="Username">
        <Input name="username" required />
      </Field>
      <Field label="Display name">
        <Input name="display_name" required />
      </Field>
    </DialogBody>
    <DialogFooter>
      {#if createError !== undefined}
        <div class="error">
          {createError}
        </div>
      {/if}
      <Button variant="primary" loading={creating}>Create</Button>
    </DialogFooter>
  </form>
</Dialog>

<style>
  h1 {
    font-size: var(--font-xl-size);
    line-height: var(--font-xl-line-height);
    font-weight: 600;
    margin-bottom: 2rem;
  }

  h2 {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    font-weight: 500;
  }

  .admin-badge {
    font-size: var(--font-xs-size);
    line-height: var(--font-xs-line-height);
    background-color: var(--color-primary-container);
    color: var(--color-on-primary-container);
    padding-inline: 0.5rem;
    padding-block: 0.125rem;
    border-radius: var(--border-radius);
  }

  .description {
    font-size: var(--font-sm-size);
    line-height: var(--font-sm-line-height);
    color: var(--color-text-secondary);
  }

  .error {
    color: var(--color-danger);
    font-size: var(--font-sm-size);
    line-height: var(--font-sm-line-height);
  }
</style>
