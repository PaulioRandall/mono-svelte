<script>
	let {
		children, //
		vmargin,
		hmargin,
		margin,
		vpad,
		hpad,
		pad,
		left,
		right,
		center,
		justify,
		border,
	} = $props()
</script>

<p
	class:mono-vmargin={vmargin}
	class:mono-hmargin={hmargin}
	class:mono-margin={margin}
	class:mono-vpad={vpad}
	class:mono-hpad={hpad}
	class:mono-pad={pad}
	class:mono-border-1={border}
	class:mono-text-align-left={left}
	class:mono-text-align-right={right}
	class:mono-text-align-center={center}
	class:mono-text-align-justify={justify}>
	{@render children?.()}
</p>

<style>
	p {
		margin: 0;
		padding: 0;
	}
</style>
