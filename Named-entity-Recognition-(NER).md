### What is Named-entity recognition 

Named-entity recognition (NER) (also known as entity identification, entity chunking and entity extraction) is a subtask of information extraction that seeks to locate and classify named entities in text into pre-defined categories such as the names of persons, organizations, locations, expressions of times, quantities, monetary values, percentages, etc.

Most research on NER systems has been structured as taking an unannotated block of text, such as this one:

    Jim bought 300 shares of Acme Corp. in 2006.

And producing an annotated block of text that highlights the names of entities:

    [Jim]Person bought 300 shares of [Acme Corp.]Organization in [2006]Time.


### NER platforms

* Dataturks - An online annotation tool to build datasets for NER. Visual UI to easily build domain-specific NER datasets in a format compatible with OpenNLP, CoreNLP etc libraries.
* BRAT an open source downloadable annotation tool for NER. Requires a little bit of setup but works well for single user use cases.
* SpaCy features fast statistical NER as well as an open-source named entity visualizer.
* GATE supports NER across many languages and domains out of the box, usable via graphical interface and also Java API
* OpenNLP includes rule-based and statistical named-entity recognition
* Stanford University also has the Stanford Named Entity Recognizer 

