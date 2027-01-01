<script>
	import styler from '../styler.js'

	let {
		children, //
		col,
		row,
		...attr
	} = $props()

	let { classes, styles, unknown } = $derived(
		styler(attr, {
			'mono-elem-box': true,
			'mono-elem-box-row': row,
			'mono-elem-box-col': col,
		})
	)
</script>

<div class={classes} style={styles} {...unknown}>
	{@render children?.()}
</div>

<style>
	.mono-elem-box {
		display: flex;
	}

	.mono-elem-box-row {
		flex-direction: row;
	}

	.mono-elem-box-col {
		flex-direction: column;
	}
</style>
