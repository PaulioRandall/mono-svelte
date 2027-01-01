<script>
	import styler from '../styler.js'

	let {
		fill, //
		cover,
		contain,
		scaleDown,
		...attr
	} = $props()

	let { classes, styles, unknown } = $derived(
		styler(attr, {
			'mono-elem-image': true,
			'mono-elem-image-fill': fill,
			'mono-elem-image-cover': cover,
			'mono-elem-image-contain': contain,
			'mono-elem-image-scale-down': scaleDown,
		})
	)
</script>

<img class={classes} style={styles} {...unknown} />

<style>
	.mono-elem-image {
		width: 100%;
		height: 100%;
	}

	.mono-elem-image-fill {
		object-fit: fill;
	}

	.mono-elem-image-cover {
		object-fit: cover;
	}

	.mono-elem-image-contain {
		object-fit: contain;
	}

	.mono-elem-image-scale-down {
		object-fit: scale-down;
	}
</style>
