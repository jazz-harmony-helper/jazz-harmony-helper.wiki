### Note Canonical Number

A 0-11 value representing one of the twelve unique note identities irrespective of actual note (i.e. octave).
The notes of the C Major scale map to this set and act as an anchor for naming all other notes.
* C: 0
* D: 2
* E: 4
* F: 5
* G: 7
* A: 9
* B: 11

This scales wraps in both directions, i.e. when applying a sharp modifier to B to get B#, you advance the Canonical Note Number of 11 by 1 to arrive at 0.

### Modifier

This is a modifier appended to a note name and applied to a Canonical Note Number, used to describe how a note letter name deviates from it's C Major Scale to Canonical Note Number mapping.

* \# (+1)
* b (-1)
* x (+2)
* bb (-2)
* #x (+3)
* bbb (-3)
* xx (+4)
* bbbb (-4)
* #xx (+5)
* bbbbb (-5)

For example, the Canonical Note Number for A is 9. Applying a flat (b, -1) to A decrements the canonical note number by one, giving us 8.

Another example, applying a quadruple flat (bbbb, -4) to D, who's Canonical Note Number is 2, yields 10.

### Canonical Note

A combination of a canonical note number, a letter name, and a modifier, which acts as one of multiple identities for a Note Canonical Number.

In conjunction with the C Major Scale Canonical Note Number mappings, we can do the following:
* Using the Canonical Note Number and letter name, we can compute the modifier.
* Using the letter name and modifier, we can compute the canonical note number.

We can use the letter name and modifier to derive the canonical note number and store this information for later. For example, D# has a letter name of D and a modifier of # (1 sharp). Therefore starting with the Note Canonical Number mapping to the note letter name in the C Major Scale (i.e., D: 2), we can apply the modifier (# 1 sharp) to find the note canonical number corresponding to D#, which is 3.

### Interval

A distance from a base note to a second note, named with respect to the seven scale degrees found in diatonic scales.
These are used to specify the root note of a specific chord in a specific key, using the root of the key as the base note. An example using simple harmonic analysis is that the iii chord in a Major key is rooted one Major Third above the tonic.
* Diminished Tonic (-1 semitone)
* Tonic (0 semitones)
* Augmented Tonic (1 semitone)
* Diminished Second (0 semitones)
* Minor Second (1 semitone)
* Major Second (2 semitones)
* Augmented Second (3 semitones)
* Diminished Third (2 semitones)
* Minor Third (3 semitones)
* Major Third (4 semitones)
* Augmented Third (5 semitones)
* Diminished Fourth (4 semitones)
* Perfect Fourth (5 semitones)
* Augmented Fourth (6 semitones)
* Diminished Fifth (6 semitones)
* Perfect Fifth (7 semitones)
* Augmented Fifth (8 semitones)
* Diminished Sixth (7 semitones)
* Minor Sixth (8 semitones)
* Major Sixth (9 semitones)
* Augmented Sixth (10 semitones)
* Diminished Seventh (9 semitones)
* Minor Seventh (10 semitones)
* Major Seventh (11 semitones)
* Augmented Seventh (12 semitones)

### Scale Degree

The number which designates the position of a note in a scale. E.g. the C Major Scale Degrees:
* C: 1
* D: 2
* E: 3
* F: 4
* G: 5
* A: 6
* B: 7

Each of the seven letter names occurs once and only once among the seven scale degrees of any diatonic scale. The letter names always occur in alphabetical order, and wrap around from G to A. The letter names may have a modifier applied to them. Another example, the scale degrees of F Minor:
* F: 1
* G: 2
* Ab: 3
* Bb: 4
* C: 5
* Db: 6
* Eb: 7

Scale degrees are used when resolving a note using an interval and a base note. E.g. when finding the note that is a Minor Sixth above C, we perform the following steps:
1. Find the scale degree corresponding to the interval. A Minor Sixth is a type of sixth, so if we were to start on scale degree 1, we would want to find the letter name of the note occupying scale degree 6.
2. The difference between these two scale degrees is 5 (6 - 1).
3. With C as our scale degree 1, we need to advance 5 letter names. C -> D -> E -> F -> G -> A; We arrive on A.
4. Using the Canonical Note Number of C, which is 0, we need to advance the Canonical Note Number the distance of a Minor Sixth, which is 8. So we arrive at 0 + 8 = 8.
5. We now resolve the actual name of the new note using the Canonical Note Number (8) and letter name (A). The Canonical Note Number of A in the C Major Scale is 9. The Canonical Note Number of the note a Minor Sixth above C is 8. Therefore the modifier need to arrive at the Canonical Note Number from the C Major Note mapping is -1, or one flat (b). Thus, our new note is Ab.