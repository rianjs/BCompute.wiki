# ToDo
### NucleotideSequences should be able to:
* Tell me what symbols are allowed, given the alphabet I specified
* Tell me the GeneticCode that was used when I created the sequence
* Tell me what the Translation rules are (governed by the GeneticCode)
* Convert from one nucleotide sequence type to another (RNA -> DNA, DNA -> RNA)
* Give me the count for the specified Nucleotide
* Give me the nucleotide sequence as a string
* Give me the GcContent as a percentage
* Calculate the Hamming distance between this nucleotide sequence, and another nucleotide sequence of the same type
* Provide the complement as a DnaSequence or RnaSequence
* Provide the reverse complement as a DnaSequence or RnaSequence

### ProteinSequences should be able to:
* Tell me what symbols are allowed, given the alphabet I specified
* Tell me the GeneticCode that was used when I created the sequence 
* Tell me what the ReverseTranslation rules are (which is governed by the GeneticCode)
* Give me the protein sequence as a string
* Give me the count for an allowed ProteinType
* Give me a DNA representation of the protein sequence (as DnaSequence object)
* Give me an RNA representation of the protein sequence (as RnaSequence object)

### ProteinAlphabet should
* Provide the AllowedCodes on demand, given the AlphabetType I specified, provided I give it a valid ProteinAlphabet
* Provide the TranscriptionTable on demand, given a GeneticCode and AlphabetType, provided I give it a valid ProteinAlphabet