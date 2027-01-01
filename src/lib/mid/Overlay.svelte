<script>
	import styler from '../styler.js'

	let {
		children, //
		...attr
	} = $props()

	let { classes, styles, unknown } = $derived(
		styler(attr, 'mono-comp-overlay') //
	)
</script>

<div class={classes} style={styles} {...unknown}>
	{@render children?.()}
</div>

<style>
	.mono-comp-overlay {
		position: fixed;
		top: 0;
		left: 0;

		width: 100vw;
		min-width: 100vw;
		max-width: 100vw;

		height: 100vh;
		min-height: 100vh;
		max-height: 100vh;

		overflow: hidden;
		pointer-events: none;

		& > :global(*) {
			pointer-events: auto;
		}
	}
</style>
