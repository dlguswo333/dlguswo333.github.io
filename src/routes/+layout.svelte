<script lang="ts">
  import '../app.css';
  import Footer from './Footer.svelte';
  import Header from './Header.svelte';
  import Overlay from '#lib/components/Overlay.svelte';
  import {shouldShowOverlay} from '#lib/store.ts';
  import {onMount} from 'svelte';
  import {customEvent, defaultTitle} from '#lib/index.ts';
  import {page} from '$app/state';
  import type {ReloadPayloadData} from '#lib/types.ts';

  interface Props {
    children?: import('svelte').Snippet;
  }

  let {children}: Props = $props();

  onMount(() => {
    if (import.meta.hot) {
      import.meta.hot.on(
        customEvent.reload,
        (payload: ReloadPayloadData) => {
          const matches = payload.paths.some(
            ({path, exact}) => (exact && path === page.url.pathname) || (!exact && page.url.pathname.startsWith(path))
          );
          if (matches) {
            console.log(`${customEvent.reload} activated...`);
            window.location.reload();
          }
        }
      );
    }
  });
</script>
<svelte:head>
  <title>{defaultTitle}</title>
</svelte:head>
<Header />
{@render children?.()}
<Footer />
{#if $shouldShowOverlay}
  <Overlay />
{/if}
