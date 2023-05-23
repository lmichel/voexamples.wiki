# Table of content
1. [Foreword](#foreword)
2. [How to create a new page of examples](#how-to-create-a-new-page-of-examples)
     - [Index](#index)
     - [Title](#title)
     - [Description](#description)
     - [Usage](#usage)
     - [Query](#query)
     - [Step Query](#step-query)
     - [Image](#image)
     - [URI](#Uri)
# Foreword

# How to create a new page of examples
## Index
The index is a text file containing the display order of all the components created for the page, the syntax of this file goes like so:

_index.txt:_
```text
element-type_name_1
element-type_name_2
...
element-type_name_N 
```
> Here, the `element-type_name_1` will be displayed the first and `element-type_name_N` the last.
## Title
The title component will be the title of the page displayed in the use cases and examples page list and at the top of the example.

_title.txt:_
```text
My Title
```
## Description
The description component contains explanations about the page subject, or anything else.

_description.txt:_
```text
Here is an awesome description

It can goes on several lines too!
```
> You can have as much description componenent as you want in a page, as long as an index file is present and thoses descriptions are described in it.

> If the name of your component is strictly `description.txt` the content of the file will be displayed as the abstract in the page list (see this example)
## Usage
The usage component contains explanations about anything, or anything else.

_usage.txt:_
```text
Here is a blank usage text
```
## Query
The query component is used to display a code block according to implemented syntax, such as XML.

_query.txt_
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!-- This is an example query in a .txt file ! -->
```

_query.xml_
```xml
<!-- This is an example query in a .xml file ! -->
```
> Note that if you use `.txt` file format for XML, you'll have to specify the xml version in the header just like the example above. If you specify the according extension of your query, this addition is no longer mandatory.
## Step Query
The step query component is useful to display step by step a demonstration of a code block. 
It is composed of a [description](#description) and a [query](#query) for each step.
## Image
## URI
