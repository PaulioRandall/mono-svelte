<script>
	import styler from '../styler.js'

	let { value = $bindable(''), ...attr } = $props()
	let { classes, styles, unknown } = $derived(
		styler(attr, 'mono-elem-textarea') //
	)
</script>

<textarea class={classes} style={styles} rows="1" {...unknown} bind:value
></textarea>

<style>
	.mono-elem-textarea {
		margin: 0;
		padding: var(--space-0_5);
		min-height: var(--space-2_5);

		background: var(--color-1);
		outline: var(--border-blur);

		font-size: var(--font-size-md);
		font-family: var(--font-family-nunito);

		&:enabled {
			box-shadow: 0 0 3px 2px var(--color-3);
		}

		&:enabled:hover {
			background: var(--color-2);
		}

		&:enabled:focus {
			color: var(--color-1);
			background: var(--color-4);
			outline: var(--border-1);
			box-shadow: inset 0 0 3px 2px var(--color-4);
		}
	}
</style>
