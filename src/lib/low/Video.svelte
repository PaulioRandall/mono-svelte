<script>
	import styler from '../styler.js'
	import MediaSvox from '../svox/MediaSvox.svelte'

	let {
		src, //
		type = undefined,
		svox = $bindable(new MediaSvox()),
		fill,
		cover,
		contain,
		scaleDown,
		...attr
	} = $props()

	let { classes, styles, unknown } = $derived(
		styler(attr, {
			'mono-elem-video': true, //
			'mono-elem-video-fill': fill,
			'mono-elem-video-cover': cover,
			'mono-elem-video-contain': contain,
			'mono-elem-video-scale-down': scaleDown,
		})
	)

	function setSvox(node) {
		svox?.setElement(node.parentNode)
		return () => svox?.unsetElement()
	}
</script>

<video class={classes} style={styles} {...unknown}>
	<source {src} {type} {@attach setSvox} />
	Unsupported video format '{type}'.
</video>

<style>
	.mono-elem-video {
		width: 100%;
		height: 100%;
	}

	.mono-elem-video-fill {
		object-fit: fill;
	}

	.mono-elem-video-cover {
		object-fit: cover;
	}

	.mono-elem-video-contain {
		object-fit: contain;
	}

	.mono-elem-video-scale-down {
		object-fit: scale-down;
	}
</style>
