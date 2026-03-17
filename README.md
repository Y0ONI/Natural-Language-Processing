# Unit 6 - Natural Language Processing Project

## Introduction

Natural language processing (NLP) is used in many apps and devices to interact with users and make meaning of text to determine how to respond, find information, or to create new text. Your goal is to use natural language processing techniques to identify structure, patterns, and meaning in a text to have conversations with a user, execute commands, perform manipulations on the text, or generate new text.

## Requirements

Use your knowledge of object-oriented programming, ArrayLists, the String class, and algorithms to create a program that uses natural language processing techniques:

- **Create at least two ArrayLists** – Create at least two ArrayLists to store the data used in your program, such as data from text files or entered by the user.
- **Implement one or more algorithms** – Implement one or more algorithms that use loops and conditionals to find or manipulate elements in an ArrayList or String object.
- **Use methods in the String class** - Use one or more methods in the String class in your program, such as to divide text into sentences or phrases.
- **Use at least one natural language processing technique** – Use a natural language processing technique to process, analyze, and/or generate text.
- **Document your code** – Use comments to explain the purpose of the methods and code segments and note any preconditions and postconditions.

## UML Diagram

![UML Diagram for my project](UMLdiagram.png)

## Video

[![Thumbnail for my project](youtube.png)](https://www.youtube.com/watch?v=1ECpnj10Aw8)

## Project Description
My project handles two types of data: artist ages and speech filler words. I built an AgeArtist class that pulls ages from a file into a standard array and a RemoveFillerWords class that cleans up speeches stored in an ArrayList to make them sound more natural. To make this work, I used string manipulation methods like indexOf and substring to process the text.

## NLP Techniques
We utilized several key Java methods to perform text parsing and data extraction. We used indexOf() to locate specific delimiters, substring() to slice the text into manageable pieces, and parseInt() to transform those string fragments into integers. Together, these tools form the core of our NLP logic for sorting and processing information.