# Locating Fragments

In the original CO data each apparatus entry is attached to its line as a whole. For instance, the entry about `cui` in the first line of poem 1 (`cui dono lepidum nouom libellum`) is linked to that line, rather than to the word `cui` inside it.

In Cadmus instead we would rather want to attach each entry to its exact reference in the text. Anyway, only some entries have an explicit lemma; also, it can be the case that it's not exactly in the form it appears in the reference text.

More generally, the wording in entries and their typologies are so various that attempting to provide an automated location procedure would be much more costly and error-prone than letting a human operator adjust it during editing.

So, here the approach is minimalistic, and just provides a location for those entries having an evident clue (e.g. the word repeated literally, or with a few differences, from the source text, even though there might be corner cases where the same word is repeated in the line), while assigning a fake, unique location to all the others.

The fake location always has the true value for its Y coordinate, while it starts numbering from 1000 for the X coordinate. This grants that such high values cannot reference any existing word in the line.

Looking for something similar to the lemma in a text is not a trivial task, as usually fuzzy matching algorithms are applied to two texts as a whole, to determine their similarity expressed with a numeric score. In this case instead we want to look for a similar word everywhere inside a larger text; for instance, we may want to find `lepidum ex` inside `cui dono lepidum nouuom libellum`. If we search for the exact lemma we will find nothing; nor we can just compare the whole verse with a couple of words: not only because the lengths of the two texts are so different, but also because we would not be satisfied in knowing that they are similar. In fact, we want to find where in the larger text the lemma occurs; this is essential to be able to determine the location of the lemma, and thus to locate its fragment.

Thus, my approach here is using a modified version of the famous Levenshtein string distance matching algorithm, capable of finding the portion of a larger string (the "haystack" in IT lingo) most similar to a smaller string (the "needle" to be found in that haystack), if any. This version provides a similarity score together with an approximate index and length inside the haystack text. When the similarity is above a predefined treshold (here 80%), this is considered a match, so that its first corresponding word is used for locating the lemma and its fragment. This might require adjustments, but it works for enough cases to be useful in avoiing too much manual work later during editing.

## Entries and Fragments

Given that often entries referring to the same lemma follow each other without an explicit text reference, the strategy is just looking for this text reference in the first entry of each fragment. When found, the whole fragment gets located according to that.

Also, if several fragments get the same location, all the fragments included between the first and the last one having that location get merged into a unique fragment. This merging happens even when any fragment in the merge range has been located elsewhere, as we can assume that all the entries about the same lemma should follow each other, rather than being interpolated with entries related to other parts of the same verse. So, if two equally located fragments are separated by a differently located fragment, the former location is discarded in favor of the two equal locations.

Apart from pursuing a semantic unity, meging avoids overlapping fragments, which are not allowed by design. Merges are signaled by the fact that the fragment ID and line ID in the tag of each fragment get appended to the target fragment after a dash.

The whole logic of fragment location and merging is implemented by an independent component, the `FragmentLocator`, which is used by the apparatus parsers context whenever an apparatus part is completed.
