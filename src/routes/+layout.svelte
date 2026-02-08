<script lang="ts">
	import './layout.css';
	  import { Navbar, NavBrand, NavHamburger, Search, ToolbarButton } from "flowbite-svelte";
  import { SearchOutline } from "flowbite-svelte-icons";
  import { fade } from "svelte/transition";
  import bookImg from '$lib/assets/book.png';

  import { Sidebar, SidebarGroup, SidebarItem, SidebarDropdownWrapper, SidebarButton, uiHelpers } from "flowbite-svelte";
  import { AddressBookSolid, ChevronDoubleUpOutline, ChevronDoubleDownOutline, HomeSolid } from "flowbite-svelte-icons";
  import { page } from "$app/state";
  let activeUrl = $state(page.url.pathname);
  const demoSidebarUi = uiHelpers();
  let isDemoOpen = $state(false);
  const closeDemoSidebar = demoSidebarUi.close;

  const sidebarMatch: string | string[] = "docs/components/sidebar";
  const matchesRoute = $derived.by(() => {
    const list = Array.isArray(sidebarMatch) ? sidebarMatch : [sidebarMatch];
    return list.some((p) => activeUrl.startsWith(`/${p}`));
  });

  $effect(() => {
    isDemoOpen = demoSidebarUi.isOpen;
    activeUrl = page.url.pathname;
  });

	let { children } = $props();
</script>

<Navbar>
  {#snippet children({ hidden, toggle })}
    <NavBrand href="/">
      <img src={bookImg} class="me-3 h-6 sm:h-9" alt="Recipe book Logo" />
      <span class="self-center text-xl font-semibold whitespace-nowrap dark:text-white">Recepten boek</span>
    </NavBrand>
    <div class="flex md:order-2">
      <ToolbarButton class="block md:hidden" onclick={toggle}>
        <SearchOutline class="h-5 w-5 text-gray-500 dark:text-gray-400" />
      </ToolbarButton>
      <div class="hidden md:block">
        <Search size="md" class="ms-auto" placeholder="Zoeken..." />
      </div>
      <NavHamburger />
    </div>
    {#if !hidden}
      <div class="mt-2 w-full md:hidden" transition:fade>
        <Search size="md" placeholder="Zoeken..." />
      </div>
    {/if}
  {/snippet}
</Navbar>

<SidebarButton onclick={demoSidebarUi.toggle} class="mb-2" />
<div class="relative">
  <Sidebar
    {activeUrl}
    backdrop={false}
    isOpen={isDemoOpen}
    closeSidebar={closeDemoSidebar}
    params={{ x: -50, duration: 50 }}
    position="absolute"
    class="z-50 h-full"
    classes={{ nonactive: "p-2", active: "p-2" }}
  >
    <SidebarGroup>
      <SidebarItem label="Dashboard">
        {#snippet icon()}
          <HomeSolid class="h-6 w-6 text-gray-500 transition duration-75 group-hover:text-gray-900 dark:text-gray-400 dark:group-hover:text-white" />
        {/snippet}
      </SidebarItem>
      <SidebarDropdownWrapper label="Recepten" classes={{ btn: "p-2" }} isOpen={matchesRoute}>
        {#snippet icon()}
          <AddressBookSolid class="h-6 w-6 text-gray-500 transition duration-75 group-hover:text-gray-900 dark:text-gray-400 dark:group-hover:text-white" />
        {/snippet}
        {#snippet arrowup()}
          <ChevronDoubleUpOutline class="h-6 w-6" />
        {/snippet}
        {#snippet arrowdown()}
          <ChevronDoubleDownOutline class="h-6 w-6" />
        {/snippet}
        <SidebarItem label="Voorgerechten" href="/docs/components/sidebar" />
        <SidebarItem label="Hoofdgerechten" />
        <SidebarItem label="Toetjes" />
      </SidebarDropdownWrapper>
    </SidebarGroup>
  </Sidebar>
  </div>

{@render children()}