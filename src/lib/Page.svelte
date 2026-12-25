<script>
	let {
		children, //
		vpad,
		hpad,
		pad,
	} = $props()
</script>

<main>
	<div
		class="content"
		class:mono-vpad={vpad}
		class:mono-hpad={hpad}
		class:mono-pad={pad}>
		{@render children?.()}
	</div>
</main>

<style>
	main {
		margin: 0;
		padding: 0;
	}
</style>
