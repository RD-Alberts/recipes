<script lang="ts">
  type TagColor =
    | 'neutral'
    | 'primary'
    | 'secondary'
    | 'accent'
    | 'info'
    | 'success'
    | 'warning'
    | 'error';

  type Tag = {
    id: string;
    name: string;
    color: TagColor;
    recipeCount: number;
    updatedAt: string; // demo (later: Date)
  };

  // Demo data (vervang later door load() of fetch)
  let tags = $state<Tag[]>([
    { id: 't1', name: 'diner', color: 'primary', recipeCount: 12, updatedAt: '2 dagen geleden' },
    { id: 't2', name: 'ontbijt', color: 'secondary', recipeCount: 7, updatedAt: 'gisteren' },
    { id: 't3', name: 'italiaans', color: 'accent', recipeCount: 5, updatedAt: '1 week geleden' },
    { id: 't4', name: 'gezond', color: 'success', recipeCount: 9, updatedAt: '3 dagen geleden' },
    { id: 't5', name: 'zoet', color: 'warning', recipeCount: 4, updatedAt: '2 weken geleden' }
  ]);

  // Page controls
  let query = $state('');
  let sortBy = $state<'name' | 'count'>('name');

  // Modal state
  let tagModalOpen = $state(false);
  let tagModalMode = $state<'create' | 'edit'>('create');
  let tagModalTargetId = $state<string | null>(null);

  // Form state (create/edit)
  let formName = $state('');
  let formColor = $state<TagColor>('neutral');
  let formError = $state<string | null>(null);
  let isSaving = $state(false);

  // Delete confirm modal state
  let deleteModalOpen = $state(false);
  let deleteTargetId = $state<string | null>(null);
  let isDeleting = $state(false);
  let deleteError = $state<string | null>(null);

  // dialog refs
  let tagDialog: HTMLDialogElement | null = $state(null);
  let deleteDialog: HTMLDialogElement | null = $state(null);

  // Derived (runes => function)
  const filteredTags = $derived(() => {
    const q = query.trim().toLowerCase();
    let list = tags;

    if (q.length > 0) {
      list = list.filter((t) => t.name.toLowerCase().includes(q));
    }

    list = [...list].sort((a, b) => {
      if (sortBy === 'count') return b.recipeCount - a.recipeCount;
      return a.name.localeCompare(b.name);
    });

    return list;
  });

  const selectedTagForEdit = $derived(() => {
    if (!tagModalTargetId) return null;
    return tags.find((t) => t.id === tagModalTargetId) ?? null;
  });

  const deleteTarget = $derived(() => {
    if (!deleteTargetId) return null;
    return tags.find((t) => t.id === deleteTargetId) ?? null;
  });

  // Sync open/close with <dialog>
  $effect(() => {
    if (!tagDialog) return;

    if (tagModalOpen) {
      // showModal only in browser; effect runs client-side too
      if (!tagDialog.open) tagDialog.showModal();
    } else {
      if (tagDialog.open) tagDialog.close();
    }
  });

  $effect(() => {
    if (!deleteDialog) return;

    if (deleteModalOpen) {
      if (!deleteDialog.open) deleteDialog.showModal();
    } else {
      if (deleteDialog.open) deleteDialog.close();
    }
  });

  function badgeClass(color: TagColor) {
    // daisyUI badge color classes
    switch (color) {
      case 'primary':
        return 'badge-primary';
      case 'secondary':
        return 'badge-secondary';
      case 'accent':
        return 'badge-accent';
      case 'info':
        return 'badge-info';
      case 'success':
        return 'badge-success';
      case 'warning':
        return 'badge-warning';
      case 'error':
        return 'badge-error';
      default:
        return 'badge-neutral';
    }
  }

  function openCreateTag() {
    tagModalMode = 'create';
    tagModalTargetId = null;
    formName = '';
    formColor = 'neutral';
    formError = null;
    isSaving = false;
    tagModalOpen = true;
  }

  function openEditTag(id: string) {
    const t = tags.find((x) => x.id === id);
    if (!t) return;

    tagModalMode = 'edit';
    tagModalTargetId = id;
    formName = t.name;
    formColor = t.color;
    formError = null;
    isSaving = false;
    tagModalOpen = true;
  }

  function closeTagModal() {
    if (isSaving) return;
    tagModalOpen = false;
  }

  function onTagDialogClose() {
    // dialog can close via ESC/backdrop
    tagModalOpen = false;
  }

  function openDeleteTag(id: string) {
    deleteTargetId = id;
    deleteError = null;
    isDeleting = false;
    deleteModalOpen = true;
  }

  function closeDeleteModal() {
    if (isDeleting) return;
    deleteModalOpen = false;
  }

  function onDeleteDialogClose() {
    deleteModalOpen = false;
  }

  async function saveTag() {
    formError = null;

    const name = formName.trim();
    if (name.length < 2) {
      formError = 'Tagnaam moet minimaal 2 tekens zijn.';
      return;
    }

    // Optional: prevent duplicates (case-insensitive)
    const duplicate = tags.some(
      (t) => t.name.toLowerCase() === name.toLowerCase() && t.id !== tagModalTargetId
    );
    if (duplicate) {
      formError = 'Deze tag bestaat al.';
      return;
    }

    isSaving = true;

    try {
      // Demo “save”: mimic async
      await new Promise((r) => setTimeout(r, 400));

      if (tagModalMode === 'create') {
        const newTag: Tag = {
          id: crypto.randomUUID(),
          name,
          color: formColor,
          recipeCount: 0,
          updatedAt: 'zojuist'
        };
        tags = [newTag, ...tags];
      } else {
        // edit
        const id = tagModalTargetId;
        if (!id) return;

        tags = tags.map((t) =>
          t.id === id ? { ...t, name, color: formColor, updatedAt: 'zojuist' } : t
        );
      }

      tagModalOpen = false;
    } catch (e) {
      formError = 'Opslaan mislukt. Probeer opnieuw.';
    } finally {
      isSaving = false;
    }
  }

  async function confirmDelete() {
    deleteError = null;
    const t = deleteTarget();
    if (!t) return;

    // Je kunt hier ook afdwingen: alleen delete als recipeCount === 0
    // (of anders “detach” logic). Voor nu: demo.
    isDeleting = true;

    try {
      await new Promise((r) => setTimeout(r, 400));
      tags = tags.filter((x) => x.id !== t.id);
      deleteModalOpen = false;
    } catch (e) {
      deleteError = 'Verwijderen mislukt. Probeer opnieuw.';
    } finally {
      isDeleting = false;
    }
  }
</script>

<!-- Page header -->
<div class="flex flex-col gap-3 sm:flex-row sm:items-end sm:justify-between mb-6">
  <div>
    <h1 class="text-2xl font-semibold">Tags</h1>
    <p class="text-base-content/70">
      Beheer tags om je recepten te organiseren. Maak, bewerk en verwijder tags.
    </p>
  </div>

  <div class="flex flex-wrap items-center gap-2">
    <button class="btn btn-primary" type="button" onclick={openCreateTag}>
      Nieuwe tag
    </button>
  </div>
</div>

<!-- Toolbar -->
<div class="card bg-base-100 border border-base-300 mb-4">
  <div class="card-body gap-4">
    <div class="flex flex-col lg:flex-row lg:items-center gap-3">
      <div class="form-control w-full">
        <div class="join w-full">
          <input
            class="input input-bordered join-item w-full"
            placeholder="Zoek tags…"
            bind:value={query}
          />
          <button class="btn join-item" type="button" aria-label="Zoeken">
            <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" viewBox="0 0 24 24" fill="currentColor">
              <path fill-rule="evenodd" d="M10 4a6 6 0 1 0 3.472 10.905l3.811 3.811a1 1 0 0 0 1.414-1.414l-3.811-3.811A6 6 0 0 0 10 4Zm-4 6a4 4 0 1 1 8 0 4 4 0 0 1-8 0Z" clip-rule="evenodd" />
            </svg>
          </button>
        </div>
      </div>

      <div class="flex items-center gap-2">
        <div class="form-control">
          <select class="select select-bordered" bind:value={sortBy}>
            <option value="name">Sorteer: naam</option>
            <option value="count">Sorteer: aantal recepten</option>
          </select>
        </div>

        <div class="tooltip" data-tip="Tag toevoegen">
          <button class="btn btn-outline" type="button" onclick={openCreateTag} aria-label="Nieuwe tag">
            +
          </button>
        </div>
      </div>
    </div>

    <div class="text-sm text-base-content/70">
      Tip: Gebruik tags consistent (bijv. <span class="badge badge-ghost">diner</span>,
      <span class="badge badge-ghost">ontbijt</span>, <span class="badge badge-ghost">italiaans</span>).
    </div>
  </div>
</div>

<!-- Tags table -->
<div class="card bg-base-100 border border-base-300">
  <div class="card-body">
    <div class="flex items-center justify-between gap-2">
      <h2 class="card-title">Overzicht</h2>
      <div class="badge badge-outline">{filteredTags().length} tags</div>
    </div>

    {#if filteredTags().length === 0}
      <div class="flex flex-col items-center justify-center py-10 text-center">
        <div class="text-base-content/70">Geen tags gevonden.</div>
        <button class="btn btn-ghost mt-3" type="button" onclick={() => (query = '')}>
          Reset zoeken
        </button>
      </div>
    {:else}
      <div class="overflow-x-auto">
        <table class="table">
          <thead>
            <tr>
              <th>Tag</th>
              <th class="hidden sm:table-cell">Kleur</th>
              <th class="hidden md:table-cell">Recepten</th>
              <th class="hidden lg:table-cell">Bijgewerkt</th>
              <th class="text-right">Acties</th>
            </tr>
          </thead>
          <tbody>
            {#each filteredTags() as t (t.id)}
              <tr class="hover">
                <td>
                  <div class="flex items-center gap-3">
                    <span class={`badge ${badgeClass(t.color)} badge-outline`}>{t.name}</span>
                  </div>
                </td>

                <td class="hidden sm:table-cell">
                  <span class={`badge ${badgeClass(t.color)}`}>{t.color}</span>
                </td>

                <td class="hidden md:table-cell">
                  <span class="badge badge-ghost">{t.recipeCount}</span>
                </td>

                <td class="hidden lg:table-cell text-base-content/70">{t.updatedAt}</td>

                <td class="text-right">
                  <div class="inline-flex items-center gap-2">
                    <button class="btn btn-ghost btn-sm" type="button" onclick={() => openEditTag(t.id)}>
                      Bewerken
                    </button>

                    <button class="btn btn-ghost btn-sm text-error" type="button" onclick={() => openDeleteTag(t.id)}>
                      Verwijderen
                    </button>
                  </div>
                </td>
              </tr>
            {/each}
          </tbody>
        </table>
      </div>
    {/if}
  </div>
</div>

<!-- Create/Edit Tag Modal (dialog + daisyUI) -->
<dialog
  class="modal"
  bind:this={tagDialog}
  onclose={onTagDialogClose}
>
  <div class="modal-box max-h-[80vh] overflow-y-auto">
    <h3 class="font-semibold text-lg">
      {tagModalMode === 'create' ? 'Nieuwe tag' : 'Tag bewerken'}
    </h3>

    <p class="text-base-content/70 mt-1">
      {tagModalMode === 'create'
        ? 'Maak een nieuwe tag voor je recepten.'
        : 'Pas de naam en kleur van je tag aan.'}
    </p>

    <div class="mt-4 space-y-4">
      {#if formError}
        <div class="alert alert-error">
          <span>{formError}</span>
        </div>
      {/if}

      <div class="form-control">
        <label class="label">
          <span class="label-text">Naam</span>
        </label>
        <input
          class="input input-bordered"
          placeholder="Bijv. diner"
          bind:value={formName}
          disabled={isSaving}
        />
        <label class="label">
          <span class="label-text-alt text-base-content/60">Gebruik korte, duidelijke labels.</span>
        </label>
      </div>

      <div class="form-control">
        <label class="label">
          <span class="label-text">Kleur</span>
        </label>

        <select class="select select-bordered" bind:value={formColor} disabled={isSaving}>
          <option value="neutral">neutral</option>
          <option value="primary">primary</option>
          <option value="secondary">secondary</option>
          <option value="accent">accent</option>
          <option value="info">info</option>
          <option value="success">success</option>
          <option value="warning">warning</option>
          <option value="error">error</option>
        </select>

        <div class="mt-2">
          <span class={`badge ${badgeClass(formColor)} badge-outline`}>Preview</span>
        </div>
      </div>

      {#if tagModalMode === 'edit' && selectedTagForEdit()}
        <div class="alert">
          <span class="text-sm">
            Deze tag wordt gebruikt in <span class="font-medium">{selectedTagForEdit()!.recipeCount}</span> recepten.
          </span>
        </div>
      {/if}
    </div>

    <div class="modal-action">
      <button class="btn btn-ghost" type="button" onclick={closeTagModal} disabled={isSaving}>
        Annuleren
      </button>

      <button class="btn btn-primary" type="button" onclick={saveTag} disabled={isSaving}>
        {#if isSaving}
          <span class="loading loading-spinner loading-sm"></span>
          Opslaan…
        {:else}
          Opslaan
        {/if}
      </button>
    </div>
  </div>

  <!-- Backdrop click -->
  <form method="dialog" class="modal-backdrop">
    <button aria-label="Close" disabled={isSaving}>close</button>
  </form>
</dialog>

<!-- Delete Confirm Modal -->
<dialog
  class="modal"
  bind:this={deleteDialog}
  onclose={onDeleteDialogClose}
>
  <div class="modal-box">
    <h3 class="font-semibold text-lg">Tag verwijderen</h3>
    <p class="text-base-content/70 mt-1">
      Weet je zeker dat je de tag
      <span class="font-medium">{deleteTarget()?.name ?? ''}</span>
      wilt verwijderen?
    </p>

    {#if deleteError}
      <div class="alert alert-error mt-4">
        <span>{deleteError}</span>
      </div>
    {/if}

    {#if deleteTarget()}
      <div class="mt-4 flex flex-wrap items-center gap-2">
        <span class={`badge ${badgeClass(deleteTarget()!.color)} badge-outline`}>
          {deleteTarget()!.name}
        </span>
        <span class="badge badge-ghost">
          {deleteTarget()!.recipeCount} recepten
        </span>
      </div>
    {/if}

    <div class="modal-action">
      <button class="btn btn-ghost" type="button" onclick={closeDeleteModal} disabled={isDeleting}>
        Annuleren
      </button>

      <button class="btn btn-error" type="button" onclick={confirmDelete} disabled={isDeleting}>
        {#if isDeleting}
          <span class="loading loading-spinner loading-sm"></span>
          Verwijderen…
        {:else}
          Verwijderen
        {/if}
      </button>
    </div>
  </div>

  <form method="dialog" class="modal-backdrop">
    <button aria-label="Close" disabled={isDeleting}>close</button>
  </form>
</dialog>
