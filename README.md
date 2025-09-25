## Overview
This is the accessiblity lab for CS 408 Module 5. It's just the one static web page 'index.html.'

To view it, ensure you have the LivePreview extension installed, then go to your debugging tab in the left navigation bar.
Then, simply click the large green arrow that says "Debug Website"

## Testing
There were no tests for this lab.

## Accessibility Answers
According to the WebAim color contrast checker, the original foreground color (almost black) and background color (green)
have a color contrast ration of 2.79:1, and all 3 text and UI
tests fail. [Link to Report](https://webaim.org/resources/contrastchecker/?fcolor=2A2A2A&bcolor=008000)

When trying to navigate the original page with the keyboard, tabbing through skips the table and both images, as well as
the "Show Comments" button.

Yes, the article text can be updated to make it easier to navigate for screen reader users by putting text in \<p> elements, as well as putting the header and subheaders in the proper \<h "x"> element instead of \<font> elements.

The navigation section of the site should be using a \<nav> element instead of a \<div> element.

Yes, the images can be made accessible by adding the "alt" property to them to describe the pictures for screen readers and other visual assistive tools.

To make the \<autio> accessible, you can simply add a transcript. And to make it accessible to those who use older browsers that don't support HTML5, you can simply add a link to the raw audio file.

For the search input field, you can add an "aria-label" that adds a label that's visible to screen readers, but not on the regular page. To fix the comment section labels, simply wrap the current text in \<label> elements and add the "for" property to tie each label to the id of the proper input field.

To make the "Show/Hide Comments" button accessible, simply make it a real \<button> element.

To make the table more accessible, make the elements in the \<thead> section \<th> elements instead of \<td> elements. Also, add scoping to specify that elements are rows or columns

2 other considerations to make this web page more accessible is potentially adding aria "posts" to the page to act as markers for the visually impaired, as well as making sure that all the styling transfers over to mobile well. 