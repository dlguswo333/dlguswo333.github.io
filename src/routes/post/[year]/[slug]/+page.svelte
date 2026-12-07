<script lang="ts">
  import Category from '#lib/components/Category.svelte';
  import MainSection from '#lib/components/MainSection.svelte';
  import TOC from '#lib/components/TOC.svelte';
  import Tag from '#lib/components/Tag.svelte';
  import {onMount} from 'svelte';
  import {blogFullUrl, defaultLang, defaultOgImageUrl, defaultTitle, name} from '#lib/index.ts';
  import Lang from '#lib/components/Lang.svelte';
  import {afterNavigate} from '$app/navigation';

  let {data} = $props();

  // [workaround] Since Sveltekit may reuse components, some components may not be destroyed and recreated.
  // But data props will update. See: https://github.com/dlguswo333/dlguswo333.github.io/issues/44
  let postTitle = $derived(data.frontmatter?.title);
  let postLang = $derived(data.lang || defaultLang);
  let postOgImage = $derived.by(() => {
    const url = data.frontmatter?.coverImage || defaultOgImageUrl;
    if (/^https?:/.test(url)) {
      return url;
    }
    return new URL(url, blogFullUrl).toString();
  });
  let postAvailableLangs = $derived(data.langs);
  let getPostPathWithLang = (lang: string) => `/post/${data.date.split('-')[0]}/${data.id.replace(postLang, lang)}/`;

  onMount(() => {
    // Update document lang property on mount.
    document.documentElement.lang = postLang;
    return () => {
      // Sveltekit does not revert document title on dismount.
      // See #4.
      document.title = defaultTitle;
      document.documentElement.lang = defaultLang;
    };
  });

  afterNavigate(({shallow, type}) => {
    if (shallow && type === 'goto') return;

    // Update document lang property even in the case the component do not re-mount.
    document.documentElement.lang = postLang;
  });
</script>
<svelte:head>
  <title>{postTitle ? `${postTitle} | ` : ''}{name}'s blog</title>
  {#if postAvailableLangs.length > 1}
    {#each postAvailableLangs as lang (lang)}
      <link rel="alternate" hreflang={lang} href={new URL(getPostPathWithLang(lang), blogFullUrl).toString()} />
    {/each}
  {/if}
  {#if postOgImage}
    <meta property="og:image" content={postOgImage} />
  {/if}
</svelte:head>

<div class="flex flex-row flex-grow justify-center p-2 lg:p-0 lg:pr-[300px]">
  {#if data.tocData}
    <TOC data={data.tocData} />
  {/if}
  <!-- min-width: 0 is needed to prevent this element grow bigger than the parent -->
  <div class="flex flex-col justify-center min-w-0 my-10 md:my-15">
    {#if data.frontmatter}
      <div class="max-w-[800px] flex flex-col items-center py-6 gap-3">
        <h1 class="text-4xl font-bold text-center">{postTitle}</h1>
        <span>
          {data.date}
          {#if data.frontmatter.editedDate}
            (Edited {data.frontmatter.editedDate})
          {/if}
        </span>
        {#if data.frontmatter.category}
          <Category categoryName={data.frontmatter.category} />
        {/if}
        <div>
          {#each data.frontmatter.tags as tag, index (tag)}
            <Tag tagName={tag} marginLeft={index === 0 ? 2 : 0} marginRight={1} />
          {/each}
        </div>
        {#if postAvailableLangs.length > 1}
          <div>
            🌐
            {#each postAvailableLangs as lang (lang)}
              <Lang
                lang={lang}
                getIsActive={(lang) => postLang === lang}
                url={getPostPathWithLang(lang)}
              />
            {/each}
          </div>
        {/if}
      </div>
      <hr class="bg-gray-400 my-4" />
    {/if}
    <MainSection root={data.root} tocDataExists={!!data.tocData.length} className="post" imageSizes={data.imageSizes} />
  </div>
</div>
