<script>
	let {
		value = $bindable(''), //
		grow,
		border,
		left,
		right,
		center,
		justify,
	} = $props()
</script>

<input
	class="input"
	type="text"
	bind:value
	class:mono-flex-grow={grow}
	class:mono-border-1={border}
	class:mono-text-align-left={left}
	class:mono-text-align-right={right}
	class:mono-text-align-center={center}
	class:mono-text-align-justify={justify} />

<style>
	.input {
		margin: 0;
		padding: 0 var(--space-05);

		height: var(--space-2);

		background: var(--color-1);
		outline: var(--border-blur);

		&:focus {
			color: var(--color-1);
			background: var(--color-4);
			outline: var(--border-1);
		}
	}
</style>
