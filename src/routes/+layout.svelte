<script lang="ts">
	import './layout.css';
	import favicon from '$lib/assets/favicon.svg';
	import { Tabs } from '@skeletonlabs/skeleton-svelte';
  	import { page } from '$app/state';
	
	let { children } = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>



<Tabs value={page.url.pathname} class="mb-4">
	<Tabs.List>
		<Tabs.Trigger value="/">
			{#snippet element(attributes: Record<string, unknown>)}
				<a href="/" {...attributes}>Tab: Foo</a>
			{/snippet}
		</Tabs.Trigger>
		<Tabs.Trigger value="/bar">
			{#snippet element(attributes: Record<string, unknown>)}
				<a href="/bar" {...attributes}>Tab: Bar</a>
			{/snippet}
		</Tabs.Trigger>
		<a href="/">Regular: Foo</a>
		<a href="/bar">Regular: Bar</a>

		<Tabs.Indicator />
	</Tabs.List>
	<Tabs.Content value={page.url.pathname}>
		{@render children()}
	</Tabs.Content>
</Tabs>


