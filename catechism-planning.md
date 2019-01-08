# Backend

Details of how the Flask server and software stack should be set up.

## Parsing the ebook
The book is indexed into separate chunks. The indexing system is of our own construction and is separate from the CCC’s verse system. A chunk is either
* An paragraph with no verse index
* A header or collection of headers detailing the next paragraph(s)
* A verse (in it’s entirety, even if multiple paragraphs)

These chunks are saved sequentially in a list, which is then stored in a JSON file. The server loads the JSON file into memory when it starts. Since the catechism is static and under three megabytes, serving directly from memory is fast and easy.

A verse indexing system will then be mapped onto our indexing system, used for the verse search feature.

## Serving the text
On server start, we will have Flask load the CCC JSON file and return corresponding chunks when called for. Something like `GET https://catechism.org/api/chunk/1` or maybe even a system for multiple
verses like `GET https://catechism.org/api/chunk/1-10`

