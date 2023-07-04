# Article I, Exploring "Semantics" in React Native.

<br>
<br>
<br>

### Introducing, Article I.

<br>

###### Introduction.
The inspiration for this article stems from my recent deep dive into the world of 'React Native' while developing a mobile application. A question that piqued my interest was whether React Native, like HTML, has its own version of "semantic elements".

My research led me to the concept of "core components" in React Native, which I found to be a fascinating parallel to semantic HTML elements. This article aims to explore these core components and draw comparisons with semantic HTML.

<br>
<br>
<br>

### What Is React Native ?

<br>

###### Paragraph.
### About React Native.
React Native is a popular open-source framework developed by Facebook for building mobile applications. It allows developers to write code in JavaScript and React, and then render it as native platform-specific code. 

This means you can build applications for iOS and Android using a single codebase, significantly reducing development time and effort.

<br>
<br>

###### Paragraph.
### What is Semantics In HTML ?
Semantics in HTML refers to the use of HTML tags in a way that reflects the type of content they contain. Semantic HTML elements are those that clearly describe their meaning in both human and machine language. 

For instance, `<header>`, `<footer>`, and `<article>` are all examples of semantic elements. They not only make the web content more accessible and Search Engine Optimalization Friendly but also make code easier to maintain and read.

<br>

``` HTML
<header>
    <h1>Heading, inside of a header.</h1>
</header>

<main> 
    <section>
        <article> 
            <h2>I am part of the main content.</h2>
            <p>I am also part of the main content.</p>
        </article>

        <article> 
            <h2>I am part of the main content.</h2>
            <p>I am also part of the main content.</p>
        </article>

        <article> 
            <h2>I am part of the main content.</h2>
            <p>I am also part of the main content.</p>
        </article>
    </section>
</main>

<footer> 
    <ul> 
        <li>I am part of the footer.</li>
        <li>I am part of the footer.</li>
        <li>I am part of the footer.</li>
    </ul>
</footer>

```

<br>

``` HTML
<div class="header">
    <h1>Heading, inside of a header.</h1>
</div>

<div class="main"> 
    <div class="section">
        <div class="article"> 
            <h2>I am part of the main content.</h2>
            <p>I am also part of the main content.</p>
        </div>

        <div class="article"> 
            <h2>I am part of the main content.</h2>
            <p>I am also part of the main content.</p>
        </div>

        <div class="article"> 
            <h2>I am part of the main content.</h2>
            <p>I am also part of the main content.</p>
        </div>
    </div>
</div>

<div class="footer"> 
    <ul> 
        <li>I am part of the footer.</li>
        <li>I am part of the footer.</li>
        <li>I am part of the footer.</li>
    </ul>
</div>

```

<br>
<br>
<br>


