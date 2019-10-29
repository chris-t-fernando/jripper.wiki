Records a Triple J stream, uses sox to generate an image of the stereo spectrum, grabs the artist from Twitter and applies ID3 tags, and provides a mobile-friendly interface to listen to the audio and trim it down (intro and then return to regular programming)

**Installation**
55 19 * * 1 /triplej/streamripper.sh "Catch all" "Catch all"

**To do**
* The interface is not wonderful
* Work out how to automate (or at least give a human hints) about when the audio starts and ends, and when specific tracks start and end.  Look for the segment's intro music, look for audio applause, somehow grab snippets of the band's music and then use dejavu to match and automatically label tracks