<script>
	import './styles.css'

	let { children, margin, ...attr } = $props()
</script>

<button {...attr} class:mono-margin={margin}>
	{@render children?.()}
</button>

<style>
	button {
		display: flex;
		justify-content: center;
		align-items: center;

		border: var(--border-1);
		padding: var(--space-1);
		height: var(--space-2);
		user-select: none;
		cursor: pointer;

		background: var(--color-2);

		&:hover {
			color: var(--color-1);
			background: var(--color-4);
		}
	}
</style>
