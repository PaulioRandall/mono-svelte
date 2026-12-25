<script>
	let { children } = $props()
</script>

<main class="mono-css-reset">
	{@render children?.()}
</main>

<style>
	main {
		margin: 0;
		padding: 0;
	}
</style>
