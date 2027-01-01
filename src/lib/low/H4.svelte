<script>
	import styler from '../styler.js'

	let {
		children, //
		...attr
	} = $props()

	let { classes, styles, unknown } = $derived(
		styler(attr, 'mono--elem-h4') //
	)
</script>

<h4 class={classes} style={styles} {...unknown}>
	{@render children?.()}
</h4>

<style>
	.mono--elem-h4 {
		font-size: var(--font-size-md);
	}
</style>
