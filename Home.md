## Near-term roadmap
### NucleotideSequences should be able to:
In INucleotideSequence.cs
* ~~Tell me what symbols are allowed, given the alphabet I specified~~
* ~~Tell me the GeneticCode that was used when I created the sequence~~
* ~~Tell me what the Translation rules are (governed by the GeneticCode)~~
* ~~Transcribe from one nucleotide sequence type to another (RnaSequence to DnaSequence, DnaSequence to RnaSequence)~~
* ~~Give me the count for the specified Nucleotide, provided the Nucleotide I've asked for is in the set of allowed Nucleotides~~
* ~~Give me the nucleotide sequence as a string~~
* ~~Give me the GcContent as a percentage to five decimal places~~
* ~~Give me the Nucleotides that were used to compute the GcContent, which is based on the Alphabet I specified~~
* ~~Calculate the Hamming distance between this nucleotide sequence, and another nucleotide sequence of the same type~~
* ~~Provide the complement as a DnaSequence or RnaSequence (whatever my current type is)~~
* ~~Provide the reverse complement as a DnaSequence or RnaSequence~~
* ~~Tell me if one sequence is the same as another~~

#### Constructor parameters:
* Alphabet type: validate that the nucleotide alphabet matches the nucleotide type
* GeneticCode
* String representation of the sequence: validate that there are no symbols that aren't in the allowed set

### NucleotideAlphabet
Should be a NucleotideAlphabet object that's contained within a NucleotideSequence object.

INucleotideAlphabet.cs:
* ~~Provide the GeneticCode that's governing the AllowedSymbols, TranscriptionTable, etc.~~
* ~~Provide the AllowedSymbols on demand, which is governed by the AlphabetType I specified, provided I give it a valid NucleotideAlphabet~~
* ~~Provide the ComplementTable on demand, which is governed by the AlphabetType I have specified~~
* ~~Provide the TranscriptionTable on demand, which provides a mapping of DNA nucleotides to RNA nucleotides, and vice versa~~
* ~~Provide the TranslationTable on demand which provides triplet mappings to amino acids, which is governed by both the GeneticCode and the AlphabetType I specified (DNA triplets will be different than RNA triplets, but both will be computed based on what the GeneticCode is.)~~
* ~~Provide a set of the GcContent symbols that are used in the GC content computation, which is governed by the AlphabetType that is provided~~


####Constructor parameters:
* GeneticCode
* AlphabetType: validate that this is Nucleotide alphabet, not a protein alphabet

### ProteinSequences should be able to:
* Tell me what symbols are allowed, given the alphabet I specified
* Tell me the GeneticCode that was used when I created the sequence 
* Tell me what the ReverseTranslation rules are (which is governed by the GeneticCode)
* Give me the protein sequence as a string
* Give me the count for an allowed ProteinType
* Back translate to a DnaSequence object
* Back translate to an RnaSequence object
* Tell me if one protein sequence is the same as another

#### Constructor parameters:
* Alphabet type: validate that the protein alphabet matches the nucleotide type
* GeneticCode
* String representation of the sequence: validate that there are no symbols that aren't in the allowed set

### ProteinAlphabet should
This should probably be an object contained within an instance of a ProteinSequence object
* Provide the AllowedSymbols on demand
* Provide the TranscriptionTable on demand

#### Constructor parameters:
* GeneticCode
* AlphabetType: validate that this is protein alphabet, not a protein alphabet