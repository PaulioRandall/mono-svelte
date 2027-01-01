<script>
	import styler from '../styler.js'

	let {
		children, //
		...attr
	} = $props()

	let { classes, styles, unknown } = $derived(
		styler(attr, 'mono--elem-h3') //
	)
</script>

<h3 class={classes} style={styles} {...unknown}>
	{@render children?.()}
</h3>

<style>
	.mono--elem-h3 {
		font-size: var(--font-size-lg);
	}
</style>
