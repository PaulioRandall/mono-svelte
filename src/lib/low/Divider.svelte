<script>
	import styler from '../styler.js'

	let {
		children, //
		row = true,
		col,
		white,
		lightGrey,
		grey,
		darkGrey,
		black,
		...attr
	} = $props()

	let { classes, styles, unknown } = $derived(
		styler(attr, {
			'mono-elem-divider-row': row && !col,
			'mono-elem-divider-col': col,
			'mono-elem-divider-white': white,
			'mono-elem-divider-light-grey': lightGrey,
			'mono-elem-divider-grey': grey,
			'mono-elem-divider-dark-grey': darkGrey,
			'mono-elem-divider-black': black,
		})
	)
</script>

<div class={classes} style={styles} {...unknown}>&nbsp;</div>

<style>
	.mono-elem-divider-row {
		border-bottom: 2px solid var(--color-3);
		height: 2px;
		flex-grow: 1;
	}

	.mono-elem-divider-col {
		border-right: 2px solid var(--color-3);
		width: 2px;
		flex-grow: 1;
	}

	.mono-elem-divider-white {
		border-color: var(--color-1);
	}

	.mono-elem-divider-light-grey {
		border-color: var(--color-2);
	}

	.mono-elem-divider-grey {
		border-color: var(--color-3);
	}

	.mono-elem-divider-dark-grey {
		border-color: var(--color-4);
	}

	.mono-elem-divider-black {
		border-color: var(--color-5);
	}
</style>
