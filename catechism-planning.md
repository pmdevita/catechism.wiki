# Backend

Details of how the Flask server and software stack should be set up.

## Parsing the ebook
The book is indexed into separate chunks. The indexing system is of our own construction and is separate from the CCC’s verse system. A chunk is either
* An paragraph with no verse index
* A header or collection of headers detailing the next paragraph(s)
* A verse (in it’s entirety, even if multiple paragraphs)

These chunks are saved sequentially in a list, which is then stored in a JSON file. The server loads the JSON file into memory when it starts. Since the catechism is static and under three megabytes, serving directly from memory is fast and easy.

A verse indexing system will then be mapped onto our indexing system, used for the verse search feature.

We also need to mark where the pages would normally go for page mode on the frontend

## Serving the text
On server start, we will have Flask load the CCC JSON file and return corresponding chunks when called for. Something like `GET https://catechism.org/api/chunk/1` or maybe even a system for multiple
verses like `GET https://catechism.org/api/chunk/1-10`

# Frontend

## Viewing modes

catechism will by default have an endless scrolling mode. As you scroll up and down, content will be dynamically loaded from the server to create a seamless reading experience. However, [infinite scrolling is debatable as a UI solution](https://logrocket.com/blog/infinite-scroll/) so we will also implement a page system. The user will be able to toggle the mode they prefer.

## Last place reading

catechism will automatically save where the user is in the catechism so that if they close it out and later reopen it, they will be returned to their last location

## Offline mode

Having a webapp feature that cached the entire CCC locally would be pretty cool and useful for those with poor internet connection or no internet. Something that would need to be implemented later but requires we abstract the CCC chunk loading code now

