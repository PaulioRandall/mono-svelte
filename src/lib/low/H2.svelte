<script>
	import styler from '../styler.js'

	let {
		children, //
		...attr
	} = $props()

	let { classes, styles, unknown } = $derived(
		styler(attr, 'mono--elem-h2') //
	)
</script>

<h2 class={classes} style={styles} {...unknown}>
	{@render children?.()}
</h2>

<style>
	.mono-elem-h2 {
		font-size: var(--font-size-xl);
	}
</style>
