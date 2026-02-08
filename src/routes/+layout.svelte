<!-- src/routes/+layout.svelte (Svelte 5 / runes)
  Universele layout: Navbar + Sidebar (daisyUI drawer)
  Let op: gebruikt {@render children()} i.p.v. <slot />
-->

<script lang="ts">
  import './layout.css';
  import { page } from '$app/state';
  import bookImg from '$lib/assets/book.png';

  type Role = 'admin' | 'user';

  // Demo user state (vervang later met je echte auth/session user)
  const user = {
    name: 'Piet',
    role: 'user' as Role
  };

  // Runes state
  let mobileOpen = $state(false);

const pathname = $derived(() => page.url.pathname);
const mineFilterActive = $derived(() => page.url.searchParams.get('mine') === '1');

function isActive(href: string) {
  const path = pathname();
  return path === href || path.startsWith(href + '/');
}


  function closeMobile() {
    mobileOpen = false;
  }

  // Svelte 5: children snippet (SvelteKit)
  let { children } = $props();
</script>

<div class="min-h-screen bg-base-200">
  <div class="drawer lg:drawer-open">
    <input id="app-drawer" type="checkbox" class="drawer-toggle" bind:checked={mobileOpen} />

    <!-- CONTENT -->
    <div class="drawer-content flex flex-col">
      <!-- NAVBAR -->
      <header class="navbar bg-base-100 border-b border-base-300 sticky top-0 z-40">
        <div class="navbar-start">
          <!-- Mobile hamburger -->
          <label for="app-drawer" class="btn btn-ghost lg:hidden" aria-label="Open menu">
            <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16" />
            </svg>
          </label>

          <!-- Brand -->
          <a href="/recipes" class="btn btn-ghost text-lg font-semibold gap-2">
            <span class="inline-flex h-8 w-8 items-center justify-center rounded-xl bg-base-200">
              <img src={bookImg} alt="kookboek"/>
            </span>
            Recepten boek
          </a>
        </div>

        <!-- Desktop search -->
        <div class="navbar-center hidden lg:flex w-full max-w-xl">
          <div class="form-control w-full">
            <div class="join w-full">
              <input type="text" placeholder="Zoek recepten…" class="input input-bordered join-item w-full" />
              <button class="btn join-item" aria-label="Search">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" viewBox="0 0 24 24" fill="currentColor">
                  <path fill-rule="evenodd" d="M10 4a6 6 0 1 0 3.472 10.905l3.811 3.811a1 1 0 0 0 1.414-1.414l-3.811-3.811A6 6 0 0 0 10 4Zm-4 6a4 4 0 1 1 8 0 4 4 0 0 1-8 0Z" clip-rule="evenodd" />
                </svg>
              </button>
            </div>
          </div>
        </div>

        <div class="navbar-end gap-2">
          <!-- Primary CTA -->
          <a href="/recipes/new" class="btn btn-primary">
            <span class="hidden sm:inline">Nieuw recept</span>
            <span class="sm:hidden" aria-hidden="true">+</span>
          </a>

          <!-- User dropdown -->
          <div class="dropdown dropdown-end">
            <button class="btn btn-ghost btn-circle avatar" aria-label="User menu">
              <div class="w-10 rounded-full bg-base-200">
                <div class="h-full w-full flex items-center justify-center font-semibold">
                  {user.name.slice(0, 1).toUpperCase()}
                </div>
              </div>
            </button>

            <ul class="menu menu-sm dropdown-content mt-3 z-[1] p-2 shadow bg-base-100 rounded-box w-56">
              <li class="menu-title">
                <span class="flex items-center justify-between">
                  <span>{user.name}</span>
                  <span class="badge badge-outline">{user.role}</span>
                </span>
              </li>
              <li><a href="/profile">Profiel</a></li>
              <li><a href="/settings">Instellingen</a></li>
              <li><a href="/logout">Uitloggen</a></li>
            </ul>
          </div>
        </div>
      </header>

      <!-- Mobile search under navbar -->
      <div class="lg:hidden p-4 pb-0">
        <div class="form-control">
          <div class="join w-full">
            <input type="text" placeholder="Zoek recepten…" class="input input-bordered join-item w-full" />
            <button class="btn join-item" aria-label="Search">
              <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" viewBox="0 0 24 24" fill="currentColor">
                <path fill-rule="evenodd" d="M10 4a6 6 0 1 0 3.472 10.905l3.811 3.811a1 1 0 0 0 1.414-1.414l-3.811-3.811A6 6 0 0 0 10 4Zm-4 6a4 4 0 1 1 8 0 4 4 0 0 1-8 0Z" clip-rule="evenodd" />
              </svg>
            </button>
          </div>
        </div>
      </div>

      <!-- Page content -->
      <main class="p-4 lg:p-6">
        {@render children()}
      </main>
    </div>

    <!-- SIDEBAR -->
    <div class="drawer-side z-50">
      <label for="app-drawer" class="drawer-overlay" on:click={closeMobile} aria-label="Close sidebar"></label>

      <aside class="w-72 min-h-full bg-base-100 border-r border-base-300 flex flex-col">
        <div class="p-4">
          <div class="text-sm font-semibold text-base-content/70">Navigatie</div>

          <ul class="menu menu-md mt-3 p-0 gap-1">
            <li>
              <a href="/" class="{isActive}('/')">
            <svg
                    xmlns="http://www.w3.org/2000/svg"
                     class="h-5 w-5 opacity-80"
                    fill="currentColor"
                    viewBox="0 0 24 24"
                    stroke="currentColor">
                    <path d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6" />
                  </svg>
                  Home
              </a>
            </li>
            <li>
              <a href="/recipes" class={isActive('/recipes') && !mineFilterActive ? 'active' : ''} on:click={closeMobile}>
                <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 opacity-80" viewBox="0 0 24 24" fill="currentColor">
                  <path d="M7 4a1 1 0 0 0-1 1v14a1 1 0 0 0 1 1h10a1 1 0 0 0 1-1V7.414a1 1 0 0 0-.293-.707l-2.414-2.414A1 1 0 0 0 14.586 4H7Zm8 1.414L17.586 8H15V5.414Z" />
                </svg>
                Alle recepten
              </a>
            </li>

            <li>
              <a href="/recipes?mine=1" class={mineFilterActive() ? 'active' : ''} on:click={closeMobile}>
                <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 opacity-80" viewBox="0 0 24 24" fill="currentColor">
                  <path d="M12 12a5 5 0 1 0-5-5 5 5 0 0 0 5 5Zm-7 9a7 7 0 0 1 14 0H5Z" />
                </svg>
                Mijn recepten
              </a>
            </li>

            <li>
              <a href="/tags" class={isActive('/tags') ? 'active' : ''} on:click={closeMobile}>
                <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 opacity-80" viewBox="0 0 24 24" fill="currentColor">
                  <path d="M10.59 13.41a1.996 1.996 0 0 0 2.82 0l7.18-7.18a2 2 0 0 0 .59-1.41V4a2 2 0 0 0-2-2h-1.82a2 2 0 0 0-1.41.59L8.77 9.77a2 2 0 0 0 0 2.82l1.82 1.82ZM7 21a2 2 0 0 1-1.41-.59l-3-3a2 2 0 0 1 0-2.82l6.29-6.29 4.41 4.41L7 21Z" />
                </svg>
                Tags
              </a>
            </li>
          </ul>

          <!-- Filters (UI only) -->
          <div class="mt-6">
            <div class="text-sm font-semibold text-base-content/70 mb-2">Filters</div>
            <div class="space-y-3">
              <select class="select select-bordered w-full">
                <option selected>Categorie: alles</option>
                <option>Ontbijt</option>
                <option>Lunch</option>
                <option>Diner</option>
                <option>Zoet</option>
              </select>

              <label class="label cursor-pointer justify-start gap-3">
                <input type="checkbox" class="toggle toggle-primary" />
                <span class="label-text">Alleen met afbeelding</span>
              </label>

              <select class="select select-bordered w-full">
                <option selected>Sortering: laatste update</option>
                <option>Nieuwste</option>
                <option>Titel (A–Z)</option>
              </select>
            </div>
          </div>
        </div>

        <!-- Bottom area -->
        <div class="mt-auto border-t border-base-300 p-4">
          <ul class="menu p-0 gap-1">
            <li>
              <a href="/settings" class={isActive('/settings') ? 'active' : ''} on:click={closeMobile}>
                <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 opacity-80" viewBox="0 0 24 24" fill="currentColor">
                  <path d="M19.14 12.94a7.43 7.43 0 0 0 .05-.94 7.43 7.43 0 0 0-.05-.94l2.03-1.58a.5.5 0 0 0 .12-.64l-1.92-3.32a.5.5 0 0 0-.6-.22l-2.39.96a7.28 7.28 0 0 0-1.63-.94l-.36-2.54A.5.5 0 0 0 13.9 1h-3.8a.5.5 0 0 0-.49.42l-.36 2.54a7.28 7.28 0 0 0-1.63.94l-2.39-.96a.5.5 0 0 0-.6.22L2.71 7.78a.5.5 0 0 0 .12.64l2.03 1.58a7.43 7.43 0 0 0-.05.94c0 .32.02.63.05.94l-2.03 1.58a.5.5 0 0 0-.12.64l1.92 3.32a.5.5 0 0 0 .6.22l2.39-.96c.5.38 1.05.7 1.63.94l.36 2.54a.5.5 0 0 0 .49.42h3.8a.5.5 0 0 0 .49-.42l.36-2.54c.58-.24 1.13-.56 1.63-.94l2.39.96a.5.5 0 0 0 .6-.22l1.92-3.32a.5.5 0 0 0-.12-.64l-2.03-1.58ZM12 15.5A3.5 3.5 0 1 1 15.5 12 3.5 3.5 0 0 1 12 15.5Z" />
                </svg>
                Instellingen
              </a>
            </li>

            {#if user.role === 'admin'}
              <li>
                <details open={isActive('/admin')}>
                  <summary>
                    <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 opacity-80" viewBox="0 0 24 24" fill="currentColor">
                      <path d="M12 12a5 5 0 1 0-5-5 5 5 0 0 0 5 5Zm-7 9a7 7 0 0 1 14 0H5Z" />
                    </svg>
                    Beheer
                  </summary>
                  <ul>
                    <li><a href="/admin/users" on:click={closeMobile}>Users</a></li>
                    <li><a href="/admin/invites" on:click={closeMobile}>Invite codes</a></li>
                  </ul>
                </details>
              </li>
            {/if}
          </ul>

          <div class="mt-4 text-xs text-base-content/60">
            Ingelogd als <span class="font-medium">{user.name}</span>
          </div>
        </div>
      </aside>
    </div>
  </div>
</div>

<style>
  :global(.menu a.active) {
    font-weight: 600;
  }
</style>
