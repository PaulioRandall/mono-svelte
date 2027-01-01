<script>
	import { page } from '$app/state'
	import { Box } from '#'

	let { children, items } = $props()
</script>

{#snippet menu(items, indent = 0)}
	{#each items as item}
		{@const isThisPage = page.url.pathname === item.link}
		<Box col gap0_5 padLeft0_5={indent === 1} padLeft1={indent === 2}>
			{#if !isThisPage && item.link}
				<a class={{ 'mono-comp-this-page': isThisPage }} href={item.link}>
					{item.label}
				</a>
			{:else}
				<span class={{ 'mono-comp-this-page': isThisPage }}>
					{item.label}
				</span>
			{/if}
			{#if item.items}
				{@render menu(item.items, indent + 1)}
			{/if}
		</Box>
	{/each}
{/snippet}

<Box minViewHeight minViewWidth>
	<Box col bg4 pad0_5 padTop2 gap0_5 textColor1 width="200px" minWidth="200px">
		{@render menu(items)}
	</Box>
	<Box grow width="100%" maxWidth="100%">
		{@render children?.()}
	</Box>
</Box>

<style>
	a {
		color: var(--color-1);
	}

	.mono-comp-this-page {
		font-weight: bold;
	}
</style>
