<script>
	import {
		Box, //
		Divider,
		H1,
		H2,
		H3,
		H4,
		P,
		Paragraph,
		Button,
		TextInput,
		Textarea,
		Select,
		MediaSvox,
		Video,
		Image,
		Overlay,
	} from '#'

	let buttonToggle = $state(true)
	let textInputValue = $state('')
	let textareaValue = $state('')
	let selectOption = $state(null)
	let selectValue = $state('alice')
	let videoSvox = $state(new MediaSvox())

	function buttonLeft() {
		buttonToggle = false
	}

	function buttonRight() {
		buttonToggle = true
	}
</script>

<Box col pad1 gap1>
	<Box col padX1 gap1>
		<H1>Heading 1</H1>
		<H2>Heading 2</H2>
		<H3>Heading 3</H3>
		<H4>Heading 4</H4>
	</Box>
	<Divider row margin1 />
	<Box padX1>
		<P textIndent>
			Dental plan, Lisa needs braces. Dental plan, Lisa needs braces. Dental
			Plan. Lisa needs braces. Dental plan, Lisa needs braces. Dental Plan. Lisa
			needs braces. Dental Plan. Lisa needs braces. Dental Plan. Lisa needs
			braces.
		</P>
		<Divider col marginX1 />
		<Paragraph>
			Dental plan, Lisa needs braces. Dental plan, Lisa needs braces. Dental
			Plan. Lisa needs braces. Dental plan, Lisa needs braces. Dental Plan. Lisa
			needs braces. Dental Plan. Lisa needs braces. Dental Plan. Lisa needs
			braces.
		</Paragraph>
	</Box>
	<Divider row margin1 />
	<Box col padX1 gap1>
		<Box justifyAround>
			<Button onclick={buttonLeft} disabled={!buttonToggle}>Left</Button>
			<Button onclick={buttonRight} disabled={buttonToggle}>Right</Button>
		</Box>
		<Box gapX1>
			<TextInput bind:value={textInputValue} />
			<P>{textInputValue}</P>
		</Box>
		<Box gapX1>
			<Textarea bind:value={textareaValue} />
			<P>{textareaValue}</P>
		</Box>
		<Box gapX1>
			<Select
				bind:option={selectOption}
				bind:value={selectValue}
				options={[
					{ label: 'Alice', value: 'alice' },
					{ label: 'Bob', value: 'bob' },
					{ label: 'Charlie', value: 'charlie' },
				]} />
			<P>
				{selectOption?.label}: {selectOption?.value}
			</P>
		</Box>
	</Box>
	<Divider row margin1 />
	<Box justifyBetween alignEnd wrap>
		<Image src="images/placeholder.svg" width="auto" height="200px" />
		<Image src="images/placeholder.svg" width="auto" height="100px" />
	</Box>
	<Box maxViewWidth2 maxViewHeight2>
		<Video
			bind:svox={videoSvox}
			src="videos/test-video.mp4"
			type="video/mp4"
			controls
			border1
			fitBox />
	</Box>
</Box>
