## Near-term roadmap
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