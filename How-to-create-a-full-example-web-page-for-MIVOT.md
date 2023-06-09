# Table of content
1. [Foreword](#foreword)
2. [How to create a new page of examples](#how-to-create-a-new-page-of-examples)
     - [Index](#index)
     - [Title](#title)
     - [Subtitle](#subtitle)
     - [Description](#description)
     - [Usage](#usage)
     - [Query](#query)
     - [Step Query](#step-query)
     - [Image](#image)
     - [URI](#Uri)
3. [Overview](#overview)
# Foreword

To document the virtual observatory, this site offers a section to present examples.
In order to be able to add to this section, it is necessary to establish a universal system where it is possible for everyone to add various examples.

This system translates into the addition of text and image files directly into the web page content directories, where the formatting will be prepared automatically.

The text files are represented in the form of components, which will be the following:

# How to create a new page of examples
## Index
The index is a text file providing the display order of all the components created for the page, the syntax of this file goes like so:

_index.txt:_
```text
component_name_1
component_name_2
...
component_name_N 
```
> `component` is the name of the component (ex. [index](#index), [query](#query), ...) and `name` can be anything.
> Here, the `component_name_1` will be displayed the first and `element-type_name_N` the last.

**Be aware that the `index.txt` file is mandatory unless you have only one or none of the following components:**
* [Description](#Description)
* [Usage](#Usage)
* [Query (in .txt format)](#Query)

## Title
The title component will be the title of the page displayed in the use cases and examples page list and at the top of the example.

_title.txt:_
```text
My Title
```
<img src="https://github.com/lmichel/voexamples/blob/julien_dev/wiki_img/title_1.png"  width="40%" height="30%">
<img src="https://github.com/lmichel/voexamples/blob/julien_dev/wiki_img/title_2.png"  width="40%" height="30%">

## Subtitle
The subtitle component will be a bold text displayed as a section header.

_subtitle.txt:_
```text
My Subtitle
```
<img src="https://github.com/lmichel/voexamples/blob/julien_dev/wiki_img/subtitle.png"  width="40%" height="30%">

## Description
The description component contains explanations about the page topic, or anything else.

_description.txt:_
```text
Here is an awesome description

It can run on several lines too!
```
<img src="https://github.com/lmichel/voexamples/blob/julien_dev/wiki_img/description_1.png"  width="60%" height="30%">
<img src="https://github.com/lmichel/voexamples/blob/julien_dev/wiki_img/description_2.png"  width="60%" height="30%">

> You can have as many description componenents as you want in a page, as long as an index file is present and thoses descriptions are described in it.

> If the name of your component is strictly `description.txt` the content of the file will be displayed as a text abstract in the page list (see [this image](https://raw.githubusercontent.com/lmichel/voexamples/julien_dev/wiki_img/description_2.png))
## Usage
The usage component contains explanations about anything, or anything else.

_usage.txt:_
```text
Here is a blank usage text
```
<img src="https://github.com/lmichel/voexamples/blob/julien_dev/wiki_img/usage.png"  width="40%" height="30%">

## Query
The query component is used to display a code block according to implemented syntax, such as XML.

_query.txt_
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!-- This is an example query in a .txt file ! -->
```

<img src="https://github.com/lmichel/voexamples/blob/julien_dev/wiki_img/query_1.png"  width="40%" height="30%">

_query.xml_
```xml
<!-- This is an example query in a .xml file ! -->
```

<img src="https://github.com/lmichel/voexamples/blob/julien_dev/wiki_img/query_2.png"  width="40%" height="30%">

> Note that if you use `.txt` file format for XML, you'll have to specify the xml version in the header just like the example above. If you specify the according extension of your query, this addition is no longer mandatory.
## Step Query
The step query component is useful to display a demonstration step by step into a code block. 
It entails of a [description](#description) and a [query](#query) for each step.

To add this component to the web page, you'll need to create a new folder containing `stepquery` in its name, with an [index](#index) in it to describe the order of the steps. Here is the content of this newly created folder:

```
myPage/
├── title.txt
├── description.txt 
├── index.txt                 
└── stepquery/
    ├── description_1.txt
    ├── description_2.txt
    ├── description_3.txt
    ├── index.txt
    ├── query_1.xml
    ├── query_2.xml
    └── query_3.xml
```

_stepquery/index.txt:_
```
description_1.txt
query_1.xml
description_2.txt
query_2.xml
description_3.txt
query_3.xml
```

**Note that the `index.txt` file within the stepquery folder is mandatory and works the same way as any [index](#index) file but for the files in this subdirectory. It does not replace the `index.txt` present in the root folder.**

<img src="https://github.com/lmichel/voexamples/blob/julien_dev/wiki_img/stepquery_1.png"  width="40%" height="30%">
<img src="https://github.com/lmichel/voexamples/blob/julien_dev/wiki_img/stepquery_2.png"  width="40%" height="30%">
<img src="https://github.com/lmichel/voexamples/blob/julien_dev/wiki_img/stepquery_3.png"  width="40%" height="30%">

## Image
To add an image component, simply add the image file into the page directory.

<img src="https://github.com/lmichel/voexamples/blob/julien_dev/wiki_img/image_1.png"  width="40%" height="30%">
<img src="https://github.com/lmichel/voexamples/blob/julien_dev/wiki_img/image_2.png"  width="40%" height="30%">

> Note that the format detected by the website are only `.jpg` and `.png`.

> Don't forget to add the image file name into the index at the position you want it to be displayed.
## URI
This component allows users to put URI to either a file within the page directory, or a URL to a website.


_uri.txt_
```
https://www.website.example.com/test/
```

<img src="https://github.com/lmichel/voexamples/blob/julien_dev/wiki_img/uri.png"  width="40%" height="30%">

> Note that this component will act as the default component for every file specified in the index which are not detected as any "typed" component like [description](#description), [query](#query), [usage](#usage), ... (For example an `.xml` file which does not contain `query` in its name.)

# Overview

![Overview](https://github.com/lmichel/voexamples/blob/julien_dev/wiki_img/overview.png)


