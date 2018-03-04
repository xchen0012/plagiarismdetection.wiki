# PlagiarismDetectionCommandApp
This project is a command-line program that performs plagiarism detection using a N- tuple comparison algorithm allowing for synonyms in the text.
There are four classes:
1. IFileReader (abstract class for mock purporse)
2. FileWordReader (extends IFileReader)-- tokenize file, return each word stream
3. Synonyms -- leverage union-find algoritm to find synonyms
4. PlagiarismDetection -- implement N- tuple comparison algorithm

## Assumption
1. Input file sentence are separated by space
2. Ignore the input case
3. Only compare minimum word count of file 1 and file 2 
4. Keep only one digit after decimal in final output

##Algorithm Analyze
1. Build Synonyms parent map cause O(m), where m is number of word in synonyms file
2. Iterate two files, and one time to judge whether two word similar is O(1), so total time is O(2*n), where n is minimum number of word of two files.
3. Total time complexity is O(n+m)

## Usage
Put 3 or 4 arguments into program:
1. file name of a list of synonyms
2. input file 1
3. input file 2
4. the tuple size (default 3)

Output percentage of two files plagiarism.


## Further improvement
1. We could use multi-thread to reduce the runtime. Idea is: split file into t (number of threads), where each file should contains n-1(n is tuple size) word from before file. Then apply similar algorithm to caculate number of similar tuples, sum them and derived final score.




