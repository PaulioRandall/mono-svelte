<script>
	import InputElement from './InputElement.svelte'

	let {
		children, //
		value = $bindable(''),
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

<InputElement {...attr} class="mono-input" type="text" bind:value />

<style>
	:global(.mono-input) {
		margin: 0;
		padding: 0 var(--space-05);
		height: var(--space-2);

		background: var(--color-1);
		outline: var(--border-blur);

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
