<script>
	let {
		children, //
		grow,
		wrap,
		between,
		around,
		center,
		left,
		right,
		vmargin,
		hmargin,
		margin,
		vpad,
		hpad,
		pad,
		vgap,
		hgap,
		gap,
		border,
	} = $props()
</script>

<div
	class="column"
	class:mono-flex-grow={grow}
	class:mono-flex-wrap={wrap}
	class:mono-vmargin={vmargin}
	class:mono-hmargin={hmargin}
	class:mono-margin={margin}
	class:mono-vpad={vpad}
	class:mono-hpad={hpad}
	class:mono-pad={pad}
	class:mono-vgap={vgap}
	class:mono-hgap={hgap}
	class:mono-gap={gap}
	class:mono-justify-space-between={between}
	class:mono-justify-space-around={around}
	class:mono-justify-center={center}
	class:mono-justify-left={left}
	class:mono-justify-right={right}
	class:mono-border-1={border}>
	{@render children?.()}
</div>

<style>
	.column {
		display: flex;
		flex-direction: column;
	}
</style>
