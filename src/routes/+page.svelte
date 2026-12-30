<script>
	import '#/styles.css'
	import {
		Page, //
		Col,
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
		RowDivider,
		ColDivider,
	} from '#'

	let buttonToggle = $state(true)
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
	<Col pad1 gap1>
		<H1>Heading 1</H1>
		<H2>Heading 2</H2>
		<H3>Heading 3</H3>
		<H4>Heading 4</H4>
		<RowDivider />
		<Row>
			<Paragraph textIndent>
				Dental plan, Lisa needs braces. Dental plan, Lisa needs braces. Dental
				Plan. Lisa needs braces. Dental plan, Lisa needs braces. Dental Plan.
				Lisa needs braces. Dental Plan. Lisa needs braces. Dental Plan. Lisa
				needs braces.
			</Paragraph>
			<ColDivider />
			<Paragraph>
				Dental plan, Lisa needs braces. Dental plan, Lisa needs braces. Dental
				Plan. Lisa needs braces. Dental plan, Lisa needs braces. Dental Plan.
				Lisa needs braces. Dental Plan. Lisa needs braces. Dental Plan. Lisa
				needs braces.
			</Paragraph>
		</Row>
		<RowDivider />
		<Row justifyAround>
			<Button onclick={buttonLeft} disabled={buttonToggle}>Left</Button>
			<Button onclick={buttonRight} disabled={!buttonToggle}>Right</Button>
		</Row>
		<Row rowGap1>
			<TextInput bind:value={textInputValue} />
			<Paragraph>{textInputValue}</Paragraph>
		</Row>
		<Row rowGap1>
			<TextArea bind:value={textareaValue} />
			<Paragraph>{textareaValue}</Paragraph>
		</Row>
		<Row rowGap1>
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
		<RowDivider />
		<Row alignRight flexWrap>
			<Image
				src="images/placeholder.svg"
				height="200px"
				maxViewWidth2
				maxViewHeight2 />
			<Image
				src="images/placeholder.svg"
				height="300px"
				maxViewWidth2
				maxViewHeight2 />
		</Row>
		<Row>
			<Video
				bind:svox={videoSvox}
				src="videos/test-video.mp4"
				type="video/mp4"
				controls
				border1
				minViewWidth2
				maxViewWidth2
				maxViewHeight2 />
		</Row>
	</Col>
</Page>
