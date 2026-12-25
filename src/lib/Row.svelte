<script>
	import Element from './Element.svelte'

	let {
		children, //
		...attr
	} = $props()
</script>

<Element {...attr} tag="div" class="mono-row">
	{@render children?.()}
</Element>

<style>
	:global(.mono-row) {
		display: flex;
		flex-direction: row;
	}
</style>
