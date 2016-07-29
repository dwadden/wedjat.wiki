This guide is should help end users of Wedjat get started with the program. It is a work in progress. Our goal is to make Wedjat easily customizable for people with a range of abilities. For now, this document provides instructions to configure and use Wedjat for "scanning" - the mode of input for which Wedjat was designed.

## How does scanning work?

Wedjat was designed for a woman with [Locked-in syndrome](https://en.wikipedia.org/wiki/Locked-in_syndrome). This woman - let's call her Jane - is able to move her eyes, but not the other voluntary muscles of her body. Her eye control and vision are impaired, and therefore she is unable to use eye tracking software, or to select an item visually from a screen. Her hearing is good, however and she can communicate by aurally scanning the alphabet.

The alphabet is divided up into four blocks: A-F, G-M, N-S, and T-Z. Her friend will speak, slowly, the numbers "1"..., "2"..., "3", etc.  When the friend reaches the block containing the letter Jane wishes to spell, Jane will gaze upward. At this point the friend will scan through the letters in that block. For instance, if Jane gazed upward on "2", then the friend will slowly speak "G"..., "H", etc. If Jane is spelling the word "Hello", then she will gaze upward as "H" is being spoken. This upward gaze indicates to the friend that Jane has selected a letter. The process now repeats, with the friend saying "1",..., "2", etc. When Jane has given enough letters, the friend will offer a guess for the whole word or sentence she thinks Jane is spelling, and Jane can either confirm or continue scanning. While this is time-consuming, Jane has written a book in this fashion.

![letter grid](./img/letter-grid.png)

A note to the mathematical reader: the order of letters in this scanning scheme is not optimal. The letters should be arranged to minimize the expected number of announcements by the friend per entry by Jane. Such an arrangement could be determined given a table of letter frequencies. This was not done for Jane because she is used to her current system. In addition, the letter grid could actually be re-arranged dynamically after the entry of every letter (according to, say, a bigram model of text). This would speed up entry for a user who could reliably see the screen. Since Jane's vision is limited, however, the feature was not implemented for her. But all these features would be great, and contributors are welcome.

## How does Wedjat work?

Below is a screenshot of the Wedjat UI.

![wedjat UI](./img.wedjat-ui.png)

Wedjat mimics the role of Jane's friend, who announced options and awaited an upward gaze from Jane as confirmation.
