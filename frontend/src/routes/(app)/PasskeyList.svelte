<script lang="ts">
  import { finishPasskeyRegistration, startPasskeyRegistration } from "#lib/client/sdk.gen.ts";
  import type { UserPasskey } from "#lib/client/types.gen.ts";
  import Button from "#lib/ui/Button.svelte";
  import Dialog from "#lib/ui/Dialog.svelte";
  import DialogBody from "#lib/ui/DialogBody.svelte";
  import DialogFooter from "#lib/ui/DialogFooter.svelte";
  import DialogTitle from "#lib/ui/DialogTitle.svelte";
  import Field from "#lib/ui/Field.svelte";
  import Input from "#lib/ui/Input.svelte";
  import List from "#lib/ui/List.svelte";
  import ListItem from "#lib/ui/ListItem.svelte";
  import type { EventHandler } from "svelte/elements";

  type Props = {
    userId: string;
    passkeys: UserPasskey[];
    invalidate: () => void | Promise<void>;
  };

  const { userId, passkeys, invalidate }: Props = $props();

  let dialogOpen = $state(false);

  let registering = $state(false);
  let registerError: string | undefined = $state(undefined);

  const registerPasskey = async (form: HTMLFormElement, name: string) => {
    const { data: registration } = await startPasskeyRegistration({
      path: {
        user_id: userId,
      },
      throwOnError: true,
    });

    const credential = (await navigator.credentials.create({
      publicKey: PublicKeyCredential.parseCreationOptionsFromJSON(
        registration.credential_options.publicKey as PublicKeyCredentialCreationOptionsJSON,
      ),
    })) as PublicKeyCredential | null;

    if (credential === null) throw new Error("Credential is null.");

    await finishPasskeyRegistration({
      path: {
        user_id: userId,
      },
      body: {
        registration_id: registration.registration_id,
        name,
        credential: credential,
      },
      throwOnError: true,
    });

    await invalidate();
    dialogOpen = false;
    form.reset();
  };

  const handleRegisterPasskeySubmit: EventHandler<SubmitEvent, HTMLFormElement> = async (event) => {
    event.preventDefault();

    const form = event.currentTarget;
    const formData = new FormData(form);
    const name = formData.get("name")?.toString() ?? "";

    registering = true;

    try {
      await registerPasskey(form, name);
    } catch (error) {
      console.error(error);
      registerError = "Could not register passkey.";
    }

    registering = false;
  };
</script>

<section>
  <h2>Passkeys</h2>

  <List>
    {#each passkeys as passkey}
      <ListItem>
        {passkey.name}
      </ListItem>
    {/each}
    <ListItem>
      <button onclick={() => (dialogOpen = true)} data-list-action="primary">+ Add passkey</button>
    </ListItem>
  </List>
</section>

<Dialog bind:open={dialogOpen}>
  <DialogTitle>Add a passkey</DialogTitle>
  <form onsubmit={handleRegisterPasskeySubmit}>
    <DialogBody>
      <Field label="Name">
        <Input name="name" required />
      </Field>
    </DialogBody>
    <DialogFooter>
      {#if registerError !== undefined}
        <div class="error">
          {registerError}
        </div>
      {/if}
      <Button variant="primary" loading={registering}>Register</Button>
    </DialogFooter>
  </form>
</Dialog>

<style>
  h2 {
    font-size: var(--font-lg-size);
    line-height: var(--font-lg-line-height);
    font-weight: 600;
    margin-bottom: 1rem;
  }

  .error {
    color: var(--color-danger);
    font-size: var(--font-sm-size);
    line-height: var(--font-sm-line-height);
  }
</style>
