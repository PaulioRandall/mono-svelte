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

		background: var(--color-2);

		&:enabled {
			box-shadow: 0 0 3px 2px var(--color-3);
			cursor: pointer;
		}

		&:enabled:active {
			box-shadow: inset 0 0 3px 2px var(--color-4);
		}

		&:enabled:hover {
			color: var(--color-1);
			background: var(--color-3);
		}
	}
</style>
