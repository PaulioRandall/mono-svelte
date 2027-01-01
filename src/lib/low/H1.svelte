<script>
	import styler from '../styler.js'

	let {
		children, //
		...attr
	} = $props()

	let { classes, styles, unknown } = $derived(
		styler(attr, 'mono-elem-h1') //
	)
</script>

<h1 class={classes} style={styles} {...unknown}>
	{@render children?.()}
</h1>

<style>
	.mono-elem-h1 {
		font-size: var(--font-size-2xl);
	}
</style>
