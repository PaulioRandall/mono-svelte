<script>
	import '#/styles.css'
	import {
		Page,
		Col, //
		Row,
		H1,
		H2,
		H3,
		H4,
		Paragraph,
		Button,
		TextInput,
		TextArea,
		Select,
	} from '#'

	let buttonToggle = $state(false)
	let textValue = $state('')
	let textareaValue = $state('')
	let dropdownOption = $state(null)

	function buttonLeft() {
		buttonToggle = true
	}

	function buttonRight() {
		buttonToggle = false
	}
</script>

<Page>
	<Col pad gap>
		<H1>Heading 1</H1>
		<H2 border1>Heading 2</H2>
		<H3>Heading 3</H3>
		<H4 hpad>Heading 4</H4>
		<Paragraph textIndent>
			Dental plan, Lisa needs braces. Dental plan, Lisa needs braces. Dental
			Plan. Lisa needs braces. Dental plan, Lisa needs braces. Dental Plan. Lisa
			needs braces. Dental Plan. Lisa needs braces. Dental Plan. Lisa needs
			braces.
		</Paragraph>
		<Paragraph>
			Dental plan, Lisa needs braces. Dental plan, Lisa needs braces. Dental
			Plan. Lisa needs braces. Dental plan, Lisa needs braces. Dental Plan. Lisa
			needs braces. Dental Plan. Lisa needs braces. Dental Plan. Lisa needs
			braces.
		</Paragraph>
		<Row justifyAround>
			<Button onclick={buttonLeft} disabled={buttonToggle}>Left</Button>
			<Button onclick={buttonRight} disabled={!buttonToggle}>Right</Button>
		</Row>
		<Row hgap>
			<TextInput bind:value={textValue} />
			<Paragraph>{textValue}</Paragraph>
		</Row>
		<Row hgap>
			<TextArea bind:value={textareaValue} />
			<Paragraph>{textareaValue}</Paragraph>
		</Row>
		<Row hgap>
			<Select
				bind:option={dropdownOption}
				options={[
					{ label: 'Alice', value: 'alice' },
					{ label: 'Bob', value: 'bob' },
					{ label: 'Charlie', value: 'charlie' },
				]} />
			<Paragraph>
				{dropdownOption?.label}: {dropdownOption?.value}
			</Paragraph>
		</Row>
	</Col>
</Page>
