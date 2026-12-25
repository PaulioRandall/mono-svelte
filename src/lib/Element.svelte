<script>
	let {
		children, //
		tag,
		vmargin,
		hmargin,
		margin,
		vpad,
		hpad,
		pad,
		vgap,
		hgap,
		gap,
		flexGrow,
		flexShrink,
		flexWrap,
		justifyBetween,
		justifyAround,
		justifyCenter,
		justifyLeft,
		justifyRight,
		textLeft,
		textRight,
		textCenter,
		textJustify,
		textIndent,
		border0,
		border1,
		...attr
	} = $props()
</script>

<svelte:element
	this={tag}
	class:mono-vmargin={vmargin}
	class:mono-hmargin={hmargin}
	class:mono-margin={margin}
	class:mono-vpad={vpad}
	class:mono-hpad={hpad}
	class:mono-pad={pad}
	class:mono-vgap={vgap}
	class:mono-hgap={hgap}
	class:mono-gap={gap}
	class:mono-flex-grow={flexGrow}
	class:mono-flex-shrink={flexShrink}
	class:mono-flex-wrap={flexWrap}
	class:mono-justify-space-between={justifyBetween}
	class:mono-justify-space-around={justifyAround}
	class:mono-justify-center={justifyCenter}
	class:mono-justify-left={justifyLeft}
	class:mono-justify-right={justifyRight}
	class:mono-text-align-left={textLeft}
	class:mono-text-align-right={textRight}
	class:mono-text-align-center={textCenter}
	class:mono-text-align-justify={textJustify}
	class:mono-text-indent={textIndent}
	class:mono-border-0={border0}
	class:mono-border-1={border1}
	{...attr}>
	{@render children?.()}
</svelte:element>

<style>
</style>
