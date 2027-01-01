<script>
	import styler from '../styler.js'
	import MediaSvox from '../svox/MediaSvox.svelte'

	let {
		src, //
		type = '',
		svox = $bindable(new MediaSvox()),
		...attr
	} = $props()

	let { classes, styles, unknown } = $derived(
		styler(attr) //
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
