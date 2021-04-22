Highlights all the answer that you had, and scrolls to first answer. If answers border top for question as orange.


```js
// https://stackoverflow.com/questions/11039885/scrollintoview-causing-the-whole-page-to-move/54515025#54515025
function insertHTML_ByXPath( xpath, position, newElement) {
   
   let results = [];
    let query = document.evaluate(xpath, window.document, null, XPathResult.ORDERED_NODE_SNAPSHOT_TYPE, null);
    console.log(query);
    for (let i = 0, length = query.snapshotLength; i < length; ++i) {
        var elem = query.snapshotItem(i);
        elem.insertAdjacentHTML(position, newElement);
        elem.style='border:3px solid green';
        
        results.push(query.snapshotItem(i));
    }
    console.log(results);
    
    var xpathResult = document.evaluate(xpath, window.document, null, XPathResult.FIRST_ORDERED_NODE_TYPE, null );
    console.log(xpathResult);
    //https://developer.mozilla.org/en-US/docs/Web/API/Document/evaluate#result_types
     var element =  xpathResult.singleNodeValue; // Only outputs Single node for FIRST_ORDERED_NODE_TYPE then only use this.
     console.log(element);
    //element.insertAdjacentHTML(position, newElement);
    //element.style='border:3px solid orange';
    
    var ele = element;
    if (ele != null ) {
    var isChrome = !!window.chrome && (!!window.chrome.webstore || !!window.chrome.runtime);
    if (isChrome) { // Chrome
        ele.scrollIntoViewIfNeeded();
    } else {
        var inlineCenter = { behavior: 'smooth', block: 'center', inline: 'start' };
        ele.scrollIntoView(inlineCenter);
    }
    } else {
        console.log('No Answers of yours for this post');
        var xpathResult = document.evaluate('//div[@id="question"]', window.document, null, XPathResult.FIRST_ORDERED_NODE_TYPE, null );
    console.log(xpathResult);
    //https://developer.mozilla.org/en-US/docs/Web/API/Document/evaluate#result_types
     var element =  xpathResult.singleNodeValue; // Only outputs Single node for FIRST_ORDERED_NODE_TYPE then only use this.
     console.log(element);
    element.insertAdjacentHTML(position, newElement);
    element.style='border-top:3px solid orange';
    }
}

var xpath_DOMElement = '//div[@id="answers"]/*[@data-ownerid="5081877"]';
var childHTML = '<div id="Yash">My Post: <B>\"YASHWANTH\"</B></div>';
var position = 'beforeend';
insertHTML_ByXPath(xpath_DOMElement, position, childHTML);
```

```js
https://stackoverflow.com/questions/11039885/scrollintoview-causing-the-whole-page-to-move/54515025#54515025

var xpath = '//*[@id="Notes"]';
ScrollToElement(xpath);

function ScrollToElement(xpath) {
    var ele = $x(xpath)[0];
    console.log( ele );

    var isChrome = !!window.chrome && (!!window.chrome.webstore || !!window.chrome.runtime);
    if (isChrome) { // Chrome
        ele.scrollIntoViewIfNeeded();
    } else {
        var inlineCenter = { behavior: 'smooth', block: 'center', inline: 'start' };
        ele.scrollIntoView(inlineCenter);
    }
}
```