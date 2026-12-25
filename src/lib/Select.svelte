<script>
	let {
		options = [
			{
				label: 'No options!',
				value: '',
			},
		],
		option = $bindable(options[0]),
		value = $bindable(options[0].value),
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

	setOption(value)

	function onchange(node) {
		setOption(node.target.value)
	}

	function setOption(value) {
		for (const op of options) {
			if (op.value === value) {
				option = op
				return
			}
		}
	}
</script>

<select
	{...attr}
	class="mono-select"
	{onchange}
	bind:value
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
	class:mono-border-1={border1}>
	{#each options as { value, label }, i (value)}
		<option class="mono-option" selected={i === 0} {value}>{label}</option>
	{/each}
</select>

<style>
	.mono-select {
		margin: 0;
		padding: 0 var(--space-0_5);
		height: var(--space-2_5);

		background: var(--color-1);
		outline: var(--border-blur);

		font-size: var(--font-size-md);
		font-family: var(--font-family-nunito);

		&:enabled {
			box-shadow: 0 0 3px 2px var(--color-3);
		}

		&:enabled:hover {
			background: var(--color-2);
		}

		&:enabled:focus {
			color: var(--color-1);
			background: var(--color-4);
			outline: var(--border-1);
			box-shadow: inset 0 0 3px 2px var(--color-4);
		}
	}
</style>
