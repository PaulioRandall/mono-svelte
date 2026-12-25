<script>
	import {
		Page,
		Col, //
		Row,
		Paragraph,
		Button,
		TextInput,
	} from '#'

	function onclick() {
		console.log('Dental plan!')
	}

	let textValue1 = $state('')
	let textValue2 = $state('')
</script>

<Page>
	<Col pad gap>
		<Paragraph border pad>
			Dental plan, Lisa needs braces. Dental plan, Lisa needs braces. Dental
			Plan. Lisa needs braces. Dental plan, Lisa needs braces. Dental Plan. Lisa
			needs braces. Dental plan, Lisa needs braces. Dental plan, Lisa needs
			braces. Dental plan, Lisa needs braces. Dental plan, Lisa needs braces.
			Dental plan, Lisa needs braces.
		</Paragraph>
		<Row right hgap>
			<Button {onclick}>Click me!</Button>
			<Button {onclick}>Click me!</Button>
			<Button {onclick}>Click me!</Button>
		</Row>
		<Row hgap>
			<TextInput bind:value={textValue1} />
			<Paragraph hmargin>{textValue1}</Paragraph>
		</Row>
		<Row hgap>
			<TextInput bind:value={textValue2} />
			<Paragraph hmargin>{textValue2}</Paragraph>
		</Row>
	</Col>
</Page>
