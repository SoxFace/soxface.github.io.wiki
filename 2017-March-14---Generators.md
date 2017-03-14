# Topic
[Write simple asynchronous code with JavaScript generators](https://egghead.io/courses/write-simple-asynchronous-code-with-javascript-generators) by egghead.io

## I already knew
* Not much, I heard of generators before on a podcast last year. They explained it but I had no idea what they were or why you would use them.

## I learned
* you use a generator to pause a function.
* the syntax is:

```
function* createLogger() {
  console.log('Start');
  yield // this pauses the block
  console.log('End');
}

const logger = createLogger() // this is the instance of the generator
logger.next() // Returns 'Start'
logger.next() // Returns 'End'
```

* you can inc. an error in the block using ```.throw()``` with a try/catch block
* I saw him use this loop which I thought was AMAZING
```
for (let i of counter) {
  console.log(i)
}
```
* they used the package co `require('co')` and fetch `require('node-fetch')` for the async call
```
const url = "http://example.com/api/v1";
const fetch = require('node-fetch');
const co = require('co');

function* createQuoteFetcher() {
  const response = yield fetch(url);
  const quote = yield response.json();
  return `${quote.quoteText} - ${quote.quoteAuthor}`
}

const quoteFetcher = co(createQuoteFetcher);
quoteFetcher.then(quote => console.log(quote));
```

## I still want to know

- [ ] grabbing, parsing and returning responses from async calls
- [ ] why/when to use a generator in my projects
- [ ] could you use a generator to control api calls instead of lodash's throttle? 
- [ ] could you use a generator to control timing in a bot's response?