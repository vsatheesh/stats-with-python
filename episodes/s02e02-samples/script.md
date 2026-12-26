# S02E02 · What If We Only Had One July? — voiceover script (DRAFT)

Target: 6:00–7:00, including pauses while cells run. Read aloud and time it.

## 0:00 — The question  *(title card)*
In real life, we almost never have all the data. A poll asks a thousand voters, not millions. A
blood test uses a few drops, not all your blood. We look at a sample, and hope it tells us about
the whole population. So how close does a sample get? Today, we'll pretend our 2325 July days
are the whole population, and see how close different samples come to the truth.

## 0:30 — The idea: different samples, different answers  *(ten days, then three samples)*
Let's start tiny. Here are the first ten days of July 2025. Think of them as a little
population. Their mean, the population mean, is 30.5 degrees.
Now draw three days at random, like names from a hat, and take their mean: the sample mean.
The first sample gives 30.7. Draw again: 28.9. And again: 31.9.
Every sample gives a different answer, and none of them is exactly 30.5. That's called sampling
variability. It isn't a mistake. It's what happens whenever you look at only part of the data.
Two things help. Draw at random, so the sample isn't tilted towards hot or cool days. And draw
more: bigger samples usually land closer to the population mean.

## 1:45 — In Python  *(notebook; setup cell already run)*
Load the weather, and filter the July days. Their mean, our population mean, is 29.6 degrees.

*(run the first `.sample` cell)*
dot `sample` picks rows at random. The number says how many. And random state fixes the draw, so
you get the same sample every time you run it, and so does anyone else. Here are five random
July days, from all over the 75 years.

*(run the three means of five)*
Their mean is 28.9. Change the random state, and we get a new sample: 29.5. And again: 27.9.
Small samples bounce around a lot.

*(run the three means of 200)*
Now samples of 200 days. 29.7, 29.6, 29.5. All within about a tenth of a degree. The bigger the
sample, the less its mean varies.

## 3:30 — Picture + answer  *(histogram with three lines)*
Here's the population, with its mean in black. The sample of five, in orange, is almost two
degrees off. The sample of 200, in blue, is nearly on top of the truth.
So, how close does a sample get? Close, but never exactly right, and every sample gives a
slightly different answer. A sample mean is an estimate. Bigger random samples give better
estimates.

## 4:20 — Watch out: one real July isn't a random sample  *(July 2000 and 1966 cells)*
But our question was about having just one July. A real July is 31 days in a row, not 31 random
days. Here's July 2000: 26.1 degrees. And July 1966: 32.4. That's three degrees off, either way.
Random samples of 31 days almost never miss by that much. They're usually within a degree.
Why? Days in the same July aren't independent. Heatwaves and cool spells last for days, and some
summers are just hotter. So one July is a clumped sample, not a random one.
A sample only tells you about a population if it's drawn at random. A convenient sample can be
far off, and collecting more of it won't fix that.

## 5:40 — Recap + next  *(recap card)*
Let's recap. A sample is part of a population. Its mean estimates the population mean, but it
changes from sample to sample. Random samples are usually close, and bigger ones are closer. In
Python, that's dot `sample` and random state.
Next time: if we drew thousands of samples, what shape would their means make? See you there.
