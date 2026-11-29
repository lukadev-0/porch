<script lang="ts">
  import Button from "#lib/ui/Button.svelte";
  import { refreshAll } from "$app/navigation";
  import { page } from "$app/state";
  import SignOutIcon from "@lucide/svelte/icons/log-out";

  const { children, data } = $props();

  const navItems = $derived([
    { label: "Home", href: "/", exact: true },
    ...(data.user.is_admin ? [{ label: "Users", href: "/users" }] : []),
  ]);

  const signOut = async () => {
    await fetch("/api/auth/sign-out", { method: "POST" });
    refreshAll();
  };
</script>

<div class="root">
  <header class="sidebar">
    <div class="site-name">{data.configuration.name}</div>

    <nav class="nav">
      {#each navItems as navItem}
        {@const currentUrl = page.url.href.replace(/\/$/, "")}
        {@const itemUrl = new URL(navItem.href, currentUrl).href.replace(/\/$/, "")}
        {@const isActive =
          currentUrl === itemUrl || (!navItem.exact && currentUrl.startsWith(`${itemUrl}/`))}
        <a class="nav-item" href={navItem.href} data-active={isActive}>
          {navItem.label}
        </a>
      {/each}
    </nav>

    <div class="user-card">
      <div class="user-card-user-info">
        <div class="user-card-display-name">{data.user.display_name}</div>
        <div class="user-card-username">@{data.user.name}</div>
      </div>
      <Button square size="small" onclick={() => signOut()}>
        <SignOutIcon size="1rem" />
      </Button>
    </div>
    <div class="sidebar-footer">Secured by Porch</div>
  </header>
  <main>
    {@render children()}
  </main>
</div>

<style>
  .root {
    --sidebar-width: 12rem;
    display: flex;
    min-height: 100vh;
    padding: 0.5rem;
    padding-left: var(--sidebar-width);
  }

  .sidebar {
    --outer-padding: 0.5rem;
    --inner-padding: 0.75rem;
    --total-padding: calc(var(--outer-padding) + var(--inner-padding));
    position: fixed;
    left: 0;
    top: 0;
    bottom: 0;
    display: flex;
    flex-direction: column;
    width: var(--sidebar-width);
    flex-shrink: 0;
    padding-block: var(--outer-padding);
  }

  .site-name {
    font-weight: 600;
    padding-inline: var(--total-padding);
    padding-block: 0.75rem;
    border-bottom: 1px solid var(--color-outline-overlay);
  }

  .nav {
    display: flex;
    flex-direction: column;
    padding-block: 0.5rem;
    padding-inline: var(--outer-padding);
  }

  .nav-item {
    --background-color: transparent;
    position: relative;
    display: flex;
    align-items: center;
    color: var(--color-text-secondary);
    text-decoration: none;
    height: 2.25rem;
    padding-inline: var(--inner-padding);
    font-size: var(--font-sm-size);
    font-weight: 500;

    &::after {
      position: absolute;
      inset-block: 0.125rem;
      inset-inline: 0;
      content: "";
      border-radius: var(--border-radius);
      z-index: -1;
      background-color: var(--background-color);
    }

    &:hover {
      --background-color: var(--color-surface-secondary);
      color: var(--color-text);
    }

    &[data-active="true"] {
      --background-color: var(--color-primary-container);
      color: var(--color-on-primary-container);
      &::after {
        box-shadow: var(--shadow-inset-outline);
      }
    }
  }

  .user-card {
    display: flex;
    align-items: center;
    margin-block-start: auto;
    margin-inline: var(--outer-padding);
    border: 1px solid var(--color-border);
    border-radius: var(--border-radius);
    padding: 0.5rem;
  }

  .user-card-user-info {
    padding-inline: 0.25rem;
    flex-grow: 1;
    line-height: 1.3;
  }

  .user-card-display-name {
    font-size: var(--font-sm-size);
  }

  .user-card-username {
    font-size: var(--font-xs-size);
    color: var(--color-text-secondary);
  }

  .sidebar-footer {
    font-size: var(--font-xs-size);
    color: var(--color-text-secondary);
    text-align: center;
    padding: var(--outer-padding);
  }

  main {
    display: flex;
    flex-direction: column;
    width: 100%;
    background-color: var(--color-surface);
    border-radius: var(--border-radius-lg);
    padding-inline: calc(max(2rem, 50vw - 30rem));
    padding-block: 2rem;
    box-shadow: var(--shadow-inset-outline);
  }
</style>
