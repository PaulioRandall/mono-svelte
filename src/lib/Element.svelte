<script>
	const childless = ['img']

	let {
		children, //
		tag,
		height = undefined,
		minHeight = undefined,
		minHeight1,
		minHeight2,
		maxHeight = undefined,
		maxHeight1,
		maxHeight2,
		width = undefined,
		minWidth = undefined,
		minWidth1,
		minWidth2,
		maxWidth = undefined,
		maxWidth1,
		maxWidth2,
		// Flags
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
	style:height
	style:min-height={minHeight}
	class:mono-min-height-1={minHeight1}
	class:mono-min-height-2={minHeight2}
	style:max-height={maxHeight}
	class:mono-max-height-1={maxHeight1}
	class:mono-max-height-2={maxHeight2}
	style:width
	style:min-width={minWidth}
	class:mono-min-width-1={minWidth1}
	class:mono-min-width-2={minWidth2}
	style:max-width={maxWidth}
	class:mono-max-width-1={maxWidth1}
	class:mono-max-width-2={maxWidth2}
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
	{#if !childless.includes(tag)}
		{@render children?.()}
	{/if}
</svelte:element>

<style>
</style>
