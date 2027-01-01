<script>
	import {
		Box, //
		Divider,
		H1,
		H2,
		H3,
		H4,
		P,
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

<main>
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
				Plan. Lisa needs braces. Dental plan, Lisa needs braces. Dental Plan.
				Lisa needs braces. Dental Plan. Lisa needs braces. Dental Plan. Lisa
				needs braces.
			</P>
			<Divider col marginX1 />
			<P>
				Dental plan, Lisa needs braces. Dental plan, Lisa needs braces. Dental
				Plan. Lisa needs braces. Dental plan, Lisa needs braces. Dental Plan.
				Lisa needs braces. Dental Plan. Lisa needs braces. Dental Plan. Lisa
				needs braces.
			</P>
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
				<P marginLeft1>
					{selectOption?.label}: {selectOption?.value}
				</P>
			</Box>
		</Box>
		<Divider row margin1 />
		<Box alignRight wrap>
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
		</Box>
		<Box>
			<Video
				bind:svox={videoSvox}
				src="videos/test-video.mp4"
				type="video/mp4"
				controls
				border1
				minViewWidth2
				maxViewWidth2
				maxViewHeight2 />
		</Box>
	</Box>
	<Overlay right0>
		<Box absolute right2 top2 pad1 bg4 textColor1 border1>Overlay</Box>
	</Overlay>
</main>
