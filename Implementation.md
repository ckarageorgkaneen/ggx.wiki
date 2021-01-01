# Trie Indexes

For the classifier to be precise, we created trie indices for both organizations and responsibility assignments. Both are created the same way, except that we use a different ratio for the most frequent stems. The idea behind the trie indices is that certain features will be created for the classifier based on these indexes. A feature example is the number of unique patterns found in the trie indices for a given paragraph inside the PDF file.

# Features used

For each paragraph inside the Greek Government Gazette file we remove the stop-words, stem the paragraph and extract the following features:

RespA Features

MatchedPatternsCount: Number of trie index patterns found

UnqMatchedPatternsCount: Number of unique trie index patterns found

TotalMatchingCharacters: Total number of common characters found in all the matched trie index patterns

SumMatchingEntries: The sum of the weights of the patterns found

SumMatchingEntriesLength: The sum of the weights of the patterns found multiplied by the length of the pattern in characters

Matching Unigrams

Matching Bigrams

TotalMatchingRatio: Total matching characters divided by the length of the stemmed paragraph

Unique Matching Unigrams

Unique Matching Bigrams

Several features that indicate whether the sentence starts with bullets (Parenthesis or not, numerical or not).

# Organizational Features

OrgTotalMatchingCharacters

OrgMatchingUnigrams

OrgMatchingBigrams

Bullet features

The features above are similar to the RespA features but they are extracted from the organizational trie index.