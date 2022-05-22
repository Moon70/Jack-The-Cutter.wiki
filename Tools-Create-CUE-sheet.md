Create CUE sheet:
--

Creates both a [CUE sheet](https://en.wikipedia.org/wiki/Cue_sheet_(computing)) and a corresponding WAV file, to create an audio CD using a tool like [ImgBurn](https://www.imgburn.com/).

You also could, for instance, cut a concert song by song and create an audio CD out of those 'small' WAV files.

The advantage of using a CUE sheet and one big WAV file is to have no gaps between songs of a live concert or concept album.

The WAV file is an uncompressed version of the media file, but it does not contain the unnamed sections.



The %pause% keyword
--

This probably will be rarely used, it´s made for those who still prefer audio CDs.

Naming a section %pause% will create a non-silent pause on CD.

It´s best explained with an example. Imagine a live concert, the first song ends, then the singer introduces the next song or tells a story, an anecdote, whatever. And only then the second song begins.

So, where does the 'story/introduction' belong to?

- To the end of the first song? No, if you program your CD player to skip the second song, you probably don´t want to hear it.
- To the begin of the second song? No, if you jump to the second song you want to hear music, not somebody talking.
- You only want to hear the story when playing the CD from begin to end.

In this case, simply create an extra cut point to get a section containing only the story/introduction/whatever, name this section %pause%.

![Example_Pause](Example_Pause.jpg)

The image shows an example, 20 seconds 'talking' between the first two songs.

When playing the CD, at the end of track 1 my-

-Sony starts a count-down of 20 seconds

-Pioneer simply shows 0:00 time index for 20 seconds



Hint:

[foobar2000](https://www.foobar2000.org/) is able to play a CUE sheet, an easy way to check...