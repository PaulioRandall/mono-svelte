<script>
	import '#/styles.css'
	import { SidebarPage } from '#'

	let { children } = $props()
</script>

<SidebarPage
	items={[
		{
			label: 'Project',
			link: '/',
		},
		{
			label: 'Media',
			link: '/media',
			/*
			items: [
				{
					label: 'abc.mp4',
					link: '/media/abc.mp4',
				},
				{
					label: 'xyz.mp4',
					link: '/media/xyz.mp4',
				},
			],
			*/
		},
	]}>
	{@render children?.()}
</SidebarPage>
