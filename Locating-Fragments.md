# Locating Fragments

In the original CO data each apparatus entry is attached to its line as a whole. For instance, the entry about `cui` in the first line of poem 1 (`cui dono lepidum nouom libellum`) is linked to that line, rather than to the word `cui` inside it.

In Cadmus instead we would rather want to attach each entry to its exact reference in the text. Anyway, only some entries have an explicit lemma; also, it can be the case that it's not exactly in the form it appears in the reference text.

More generally, the wording in entries and their typologies are so various that attempting to provide an automated location procedure would be much more costly and error-prone than letting a human operator adjust it during editing.

So, here the approach is minimalistic, and just wants to provide a location for those entries which have an evident clue (e.g. the word repeated literally, or with a few differences, from the source text, even though there might be corner cases where that word is repeated in the line), while assigning a fake, unique location to all the others.

The fake location always has the true value for its Y coordinate, while it starts numbering from 1000 for the X coordinate. This grants that such high values cannot reference any existing word in the line.

Given that often entries referring to the same lemma follow each other without an explicit text reference, the strategy is just looking for this text reference in the first entry of each fragment. When found, the whole fragment gets located according to that.

Also, if several fragments get the same location, all the fragments included between the first and the last one having that location get merged into a unique fragment. This merging happens even when any fragment in the merge range has been located elsewhere, as we can assume that all the entries about the same lemma should follow each other, rather than being interpolated with entries related to other parts of the same verse. So, if two equally located fragments are separated by a differently located fragment, the former location is discarded in favor of the two equal locations.

Apart from pursuing a semantic unity, meging avoids overlapping fragments, which are not allowed by design. Merges are signaled by the fact that the fragment ID and line ID in the tag of each fragment get appended to the target fragment after a dash.

The whole logic of fragment location and merging is implemented by an independent component, the `FragmentLocator`, which is used by the apparatus parsers context whenever an apparatus part is completed.
