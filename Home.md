## Near-term roadmap
### NucleotideSequences should be able to:
* Tell me what symbols are allowed, given the alphabet I specified
* Tell me the GeneticCode that was used when I created the sequence
* Tell me what the Translation rules are (governed by the GeneticCode)
* Convert from one nucleotide sequence type to another (RNA -> DNA, DNA -> RNA)
* Give me the count for the specified Nucleotide, provided the Nucleotide I've asked for is in the set of allowed Nucleotides
* Give me the nucleotide sequence as a string
* Give me the GcContent as a percentage to five decimal places
* Calculate the Hamming distance between this nucleotide sequence, and another nucleotide sequence of the same type
* Provide the complement as a DnaSequence or RnaSequence (whatever my current type is)
* Provide the reverse complement as a DnaSequence or RnaSequence
* Tell me if one sequence is the same as another

### NucleotideAlphabet
* Provide the AllowedSymbols on demand, given the AlphabetType I specified, provided I give it a valid NucleotideAlphabet
* Provide the TranscriptionTable on demand, given a GeneticCode and AlphabetType, provided I give it a valid NucleotideAlphabet
* Provide the ComplementTable on demand, given the GeneticCode and AlphabetType, provided I give it a valid AlphabetType
* Provide the TranscriptionTable

Should this be a class contained within the NucleotideSequence object?

### ProteinSequences should be able to:
* Tell me what symbols are allowed, given the alphabet I specified
* Tell me the GeneticCode that was used when I created the sequence 
* Tell me what the ReverseTranslation rules are (which is governed by the GeneticCode)
* Give me the protein sequence as a string
* Give me the count for an allowed ProteinType
* Give me a DNA representation of the protein sequence (as DnaSequence object)
* Give me an RNA representation of the protein sequence (as RnaSequence object)
* Tell me if one sequence is the same as another

### ProteinAlphabet should
* Provide the AllowedSymbols on demand, given the AlphabetType I specified, provided I give it a valid ProteinAlphabet
* Provide the TranscriptionTable on demand, given a GeneticCode and AlphabetType, provided I give it a valid ProteinAlphabet