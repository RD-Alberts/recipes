<script lang="ts">
  type Role = 'admin' | 'user';

  type ActivityItem = {
    id: string;
    recipeTitle: string;
    action: 'toegevoegd' | 'aangepast' | 'verwijderd';
    by: string;
    when: string; // human readable for now
  };

  type RecipeSummary = {
    id: string;
    title: string;
    description: string;
    tags: string[];
    owner: string;
    updatedAt: string; // human readable for now
    hasImage: boolean;
  };

  // Demo user — vervang later met echte session user
  const user = {
    name: 'Piet',
    role: 'user' as Role
  };

  // UI state (runes)
  let onlyMine = $state(false);
  let withImageOnly = $state(false);
  let sortBy = $state<'updated' | 'title'>('updated');

  // Demo data (vervang later met load() data uit +page.server.ts)
  const recipes = $state<RecipeSummary[]>([
    {
      id: 'r1',
      title: 'Lasagne',
      description: 'Romige bechamel, tomatensaus en veel kaas. Perfect voor zondag.',
      tags: ['diner', 'italiaans'],
      owner: 'Piet',
      updatedAt: '2 dagen geleden',
      hasImage: true
    },
    {
      id: 'r2',
      title: 'Bananenpannenkoekjes',
      description: 'Snel ontbijt met banaan, ei en havermout. Kids-proof.',
      tags: ['ontbijt', 'zoet'],
      owner: 'Jan',
      updatedAt: 'gisteren',
      hasImage: false
    },
    {
      id: 'r3',
      title: 'Kippensoep',
      description: 'Basis bouillon met groenten. Ideaal bij verkoudheid.',
      tags: ['soep', 'gezond'],
      owner: 'Jan',
      updatedAt: '1 week geleden',
      hasImage: true
    },
    {
      id: 'r4',
      title: 'Pasta pesto',
      description: 'Klassieker met verse pesto en cherrytomaat.',
      tags: ['diner', 'snel'],
      owner: 'Piet',
      updatedAt: '3 dagen geleden',
      hasImage: true
    }
  ]);

  const activity = $state<ActivityItem[]>([
    { id: 'a1', recipeTitle: 'Lasagne', action: 'aangepast', by: 'Piet', when: '2 dagen geleden' },
    { id: 'a2', recipeTitle: 'Bananenpannenkoekjes', action: 'toegevoegd', by: 'Jan', when: 'gisteren' },
    { id: 'a3', recipeTitle: 'Kippensoep', action: 'aangepast', by: 'Jan', when: '1 week geleden' }
  ]);

  // Derived values
  const filteredRecipes = $derived(() => {
    let list = recipes.slice();

    if (onlyMine) list = list.filter((r) => r.owner === user.name);
    if (withImageOnly) list = list.filter((r) => r.hasImage);

    if (sortBy === 'title') {
      list.sort((a, b) => a.title.localeCompare(b.title));
    } else {
      // Placeholder sort: in real app sort by updatedAt timestamp
      // Keep demo order (assumed "recent first")
    }

    return list;
  });

  const stats = $derived(() => {
    const total = recipes.length;
    const mine = recipes.filter((r) => r.owner === user.name).length;
    const withImage = recipes.filter((r) => r.hasImage).length;
    return { total, mine, withImage };
  });
</script>

<!-- Page header -->
<div class="flex flex-col gap-3 sm:flex-row sm:items-end sm:justify-between mb-6">
  <div>
    <h1 class="text-2xl font-semibold">Dashboard</h1>
    <p class="text-base-content/70">
      Welkom terug, <span class="font-medium">{user.name}</span>. Overzicht van je kookboek.
    </p>
  </div>
</div>

<!-- Stats -->
<div class="stats stats-vertical lg:stats-horizontal bg-base-100 border border-base-300 w-full">
  <div class="stat">
    <div class="stat-title">Recepten</div>
    <div class="stat-value">{stats().total}</div>
    <div class="stat-desc">totaal in kookboek</div>
  </div>

  <div class="stat">
    <div class="stat-title">Mijn recepten</div>
    <div class="stat-value">{stats().mine}</div>
    <div class="stat-desc">owner = jij</div>
  </div>

  <div class="stat">
    <div class="stat-title">Met afbeelding</div>
    <div class="stat-value">{stats().withImage}</div>
    <div class="stat-desc">recepten met foto</div>
  </div>
</div>

<!-- Main grid -->
<div class="mt-6 grid grid-cols-1 lg:grid-cols-3 gap-4">
  <!-- Quick links -->
  <div class="card bg-base-100 border border-base-300">
    <div class="card-body">
      <div class="flex items-center justify-between">
        <h2 class="card-title">Snelkoppelingen</h2>
        <span class="badge badge-outline">acties</span>
      </div>

      <div class="flex flex-col gap-2">
        <a class="btn btn-outline justify-start" href="/recipes">📚 Alle recepten</a>
        <a class="btn btn-outline justify-start" href="/recipes?mine=1">🧑‍🍳 Mijn recepten</a>
        <a class="btn btn-outline justify-start" href="/tags">🏷️ Tags beheren</a>

        {#if user.role === 'admin'}
          <div class="divider my-2"></div>
          <a class="btn btn-outline justify-start" href="/admin/users">👤 Users</a>
          <a class="btn btn-outline justify-start" href="/admin/invites">🔑 Invite codes</a>
        {/if}
      </div>
    </div>
  </div>

  <!-- Activity -->
  <div class="card bg-base-100 border border-base-300 lg:col-span-2">
    <div class="card-body">
      <div class="flex items-center justify-between">
        <h2 class="card-title">Activiteit</h2>
        <span class="badge badge-outline">recent</span>
      </div>

      {#if activity.length === 0}
        <div class="alert">
          <span>Er is nog geen activiteit.</span>
        </div>
      {:else}
        <ul class="menu bg-base-100 rounded-box -mx-2">
          {#each activity as item (item.id)}
            <li>
              <a href="/recipes" class="flex items-center justify-between gap-3">
                <span class="truncate">
                  <span class="font-medium">{item.recipeTitle}</span>
                  <span class="text-base-content/70"> — {item.action} door {item.by}</span>
                </span>
                <span class="text-xs text-base-content/60 whitespace-nowrap">{item.when}</span>
              </a>
            </li>
          {/each}
        </ul>
      {/if}

      <div class="card-actions justify-end">
        <a href="/recipes" class="btn btn-ghost">Bekijk recepten</a>
      </div>
    </div>
  </div>
</div>

<!-- Filters + Recent recipes -->
<div class="mt-6 grid grid-cols-1 lg:grid-cols-2 gap-4">

  <!-- Recent recipes -->
  <div class="card bg-base-100 border border-base-300 lg:col-span-2">
    <div class="card-body">
      <div class="flex items-center justify-between gap-2">
        <h2 class="card-title">Recente recepten</h2>
        <a class="btn btn-outline btn-sm" href="/recipes">Alles bekijken</a>
      </div>
        <div class="overflow-x-auto">
          <table class="table">
            <thead>
              <tr>
                <th>Titel</th>
                <th class="hidden md:table-cell">Tags</th>
                <th class="hidden sm:table-cell">Owner</th>
                <th class="hidden lg:table-cell">Laatst</th>
                <th></th>
              </tr>
            </thead>
            <tbody>
              {#each filteredRecipes().slice(0, 6) as r (r.id)}
                <tr class="hover">
                  <td>
                    <div class="flex items-center gap-3">
                      <div class="avatar placeholder">
                        <div class="bg-base-200 text-base-content rounded-xl w-10">
                          <span class="text-xs">{r.hasImage ? 'IMG' : 'TXT'}</span>
                        </div>
                      </div>

                      <div class="min-w-0">
                        <div class="font-medium truncate">{r.title}</div>
                        <div class="text-sm text-base-content/70 truncate">{r.description}</div>
                      </div>
                    </div>
                  </td>

                  <td class="hidden md:table-cell">
                    <div class="flex flex-wrap gap-1">
                      {#each r.tags as t}
                        <span class="badge badge-ghost">{t}</span>
                      {/each}
                    </div>
                  </td>

                  <td class="hidden sm:table-cell">
                    <span class={r.owner === user.name ? 'badge badge-primary badge-outline' : 'badge badge-outline'}>
                      {r.owner}
                    </span>
                  </td>

                  <td class="hidden lg:table-cell text-base-content/70">{r.updatedAt}</td>

                  <td class="text-right">
                    <a class="btn btn-ghost btn-sm" href={`/recipes/${r.id}`}>Open</a>
                  </td>
                </tr>
              {/each}
            </tbody>
          </table>
        </div>
    </div>
  </div>
</div>
