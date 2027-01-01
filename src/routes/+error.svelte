<script>
	import { page } from '$app/state'
	import { Box, H1, P } from '#'
</script>

<main>
	<Box col pad2>
		<H1>{page.status}</H1>
		<P center>
			{page.error?.message}
		</P>
	</Box>
</main>
