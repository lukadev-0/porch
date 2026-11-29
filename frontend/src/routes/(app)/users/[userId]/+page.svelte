<script lang="ts">
  import Meta from "#lib/Meta.svelte";
  import Button from "#lib/ui/Button.svelte";
  import { goto, invalidate } from "$app/navigation";
  import PasskeyList from "../../PasskeyList.svelte";
  import { deleteUser } from "#lib/client/sdk.gen.ts";

  const { data } = $props();

  const handleDeleteUser = async () => {
    await deleteUser({
      path: {
        user_id: data.thisUser.id,
      },
    });
    await goto("/users", {
      replace: true,
    });
  };
</script>

<Meta title="@{data.thisUser.name} - Users" />

<div class="root">
  <section>
    <h1>@{data.thisUser.name}</h1>
    <p><strong>Display name:</strong> {data.thisUser.display_name}</p>
    <p><strong>ID:</strong> {data.thisUser.id}</p>
    <p><strong>Admin:</strong> {data.thisUser.is_admin ? "Yes" : "No"}</p>
  </section>

  <PasskeyList
    userId={data.thisUser.id}
    passkeys={data.passkeys}
    invalidate={() => invalidate(`user:${data.thisUser.id}:passkeys`)}
  />

  <div>
    <Button variant="danger" onclick={handleDeleteUser}>Delete user</Button>
  </div>
</div>

<style>
  @layer page {
    .root {
      display: flex;
      flex-direction: column;
      gap: 2rem;
    }

    h1 {
      font-size: var(--font-xl-size);
      line-height: var(--font-xl-line-height);
      font-weight: 600;
      margin-bottom: 1rem;
    }
  }
</style>
