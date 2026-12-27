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
		MediaSvox,
		Video,
		Image,
	} from '#'

	let buttonToggle = $state(false)
	let textInputValue = $state('')
	let textareaValue = $state('')
	let selectOption = $state(null)
	let selectValue = $state('alice')
	let videoSvox = $state(new MediaSvox())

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
			<TextInput bind:value={textInputValue} />
			<Paragraph>{textInputValue}</Paragraph>
		</Row>
		<Row hgap>
			<TextArea bind:value={textareaValue} />
			<Paragraph>{textareaValue}</Paragraph>
		</Row>
		<Row hgap>
			<Select
				bind:option={selectOption}
				bind:value={selectValue}
				options={[
					{ label: 'Alice', value: 'alice' },
					{ label: 'Bob', value: 'bob' },
					{ label: 'Charlie', value: 'charlie' },
				]} />
			<Paragraph>
				{selectOption?.label}: {selectOption?.value}
			</Paragraph>
		</Row>
		<Row justifyCenter>
			<Image src="images/placeholder.svg" maxWidth2 maxHeight2 />
		</Row>
		<Row>
			<Video
				bind:svox={videoSvox}
				src="videos/test-video.mp4"
				type="video/mp4"
				controls
				minWidth2
				maxWidth2
				minheight2
				maxHeight2 />
		</Row>
	</Col>
</Page>
