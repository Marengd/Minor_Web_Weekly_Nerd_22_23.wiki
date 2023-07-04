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
React Native is a popular open-source framework developed by Facebook for building mobile applications. It allows developers to write code in JavaScript and React, and then render it as native platform specific code. 

This means you can build applications for iOS and Android using a single codebase, significantly reducing development time and effort.

<br>
<br>
<br>

###### Paragraph.
### What is Semantics In HTML ?
Semantics in HTML refers to the use of HTML tags in a way that reflects the type of content they contain. Semantic HTML elements are those that clearly describe their meaning in both human and machine language. 

For instance, `<header>`, `<footer>`, and `<article>` are all examples of semantic elements. They not only make the web content more accessible and Search Engine Optimalization Friendly but also make code easier to maintain and read.

<br>

An example of semantic written HTML.\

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
<br>

An example of written HTML, which should be written semantic.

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

###### Paragraph.
### Semantics, As Core Components In React Native ?
In the context of React Native, core components are the building blocks of your application's user interface. They are pre- built elements that you can use to construct your app's UI, similar to how you'd use HTML tags to build a webpage.

Some examples of core components include `<View>`, `<Text>`, and `<Image>`. These components are platform agnostic and automatically render as native platform- specific User Interface elements.

<br>
<br>

###### Core Component 1.
#### View Component.
The most fundamental component for building a UI. It is a container that supports layout with flexbox, style, some touch handling, and accessibility controls.

<br>

``` JS
<View>
     <Text> Placeholder </Text>
</View>
```

<br>
<br>

###### Core Component 2.
#### Text Component.
A component for displaying text. It supports nesting, styling, and touch handlingcontrols.

<br>

``` JS
<Text>
    Hello, World!
</Text>
```

<br>
<br>

###### Core Component 3.
#### Image Component.
A component for displaying images. It supports JPEG, PNG, BMP, GIF, WebP, static images, and SVGs.

<br>

``` JS
<Image
    source={{uri: 'https://path/to/your/image.jpg'}}
/>

```

<br>
<br>

###### Core Component 4.
#### TextInput Component.

A component for inputting text into the app via a keyboard. It has features like auto-correction, auto-capitalization, placeholder text, and different keyboard types, like a numeric keypad.

<br>

``` JS
<TextInput onChangeText={text => onChangeText(text)} value={value}/>
```

<br>
<br>

###### Core Component 5.
#### ScrollView Component.
Provides a scrolling container that can host multiple components and views. It is handy for making vertical scrolls. If you have a long list of more items, you should use FlatList or SectionList instead.

<br>

``` JS
<ScrollView>
    <Text>
        Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.
    </Text>
</ScrollView>
```

###### Core Component 6.
#### Button Component.
A basic button component for handling touches that should render nicely on any platform.

<br>

``` JS
<Button
    onPress={() => {
        alert('Button Pressed!');
    }}
    title="Press Me"
/>
```

<br>
<br>

###### Core Component 7.
#### Switch Component.
Renders a boolean input. This is a controlled component that requires an onValueChange callback that updates the value prop in order for the component to reflect user actions.

<br>

``` JS
<Switch
    onValueChange={toggleSwitch}
    value={isEnabled}
/>
```

<br>
<br>

###### Core Component 8.
#### FlatList Component.
A component for rendering performant scrollable lists. It works well for long lists of data where the number of items might change over time.

<br>

``` JS
<FlatList
    data={[{key: 'Item 1'}, {key: 'Item 2'}, {key: 'Item 3'}]}
    renderItem={({item}) => <Text>{item.key}</Text>}
/>

```

<br>
<br>

###### Core Component 9.
#### SectionList Component.
Like FlatList, but for sectioned lists. It renders a list of sections with headers.

<br>

``` JS
<SectionList
    sections={[
        {title: 'Title 1', data: ['Item 1', 'Item 2']},
        {title: 'Title 2', data: ['Item 3', 'Item 4']},
    ]}
    renderItem={({item}) => <Text>{item}</Text>}
    renderSectionHeader={({section}) => <Text>{section.title}</Text>}
/>
```

<br>
<br>
<br>
<br>


###### Paragraph.
### The Relationship Between Semantic HTML and Core Components.
The concept of semantics in HTML and the use of core components in React Native share a common philosophy: using elements as they are intended to be used. Just as semantic HTML elements provide inherent functionalities and meanings, React Native's core components come with their own set of properties and behaviors. 

This allows developers to build more robust and meaningful interfaces without having to construct everything from scratch or rely heavily on generic containers like `<div>` in HTML or `<View>` in React Native.

In conclusion, while React Native does not have "semantic elements" in the same way HTML does, the philosophy of using elements for their intended purpose is very much present in the form of core components. This shared philosophy underscores the importance of semantics in both web and mobile application development.

<br>
<br>
<br>
<br>

###### Credits.
### Source Reference.

<details> 
<summary> Bron 1 </summary>

<br>

- React Native. (2023). Core Components and APIs. https://reactnative.dev/docs/components-and-apis

<br>

</details>

<br>
<br>




