This section documents the standards all user interactions in the editor adhere to.

# Interactive Presentation Area

The interactive presentation area attempt to display a graphical representation of your HTML content. In addition to graphically representing the content this section also serves as the primary means of navigating to subsets of content that can be manipulated.

## Components

The interactive presentation layer is made up of several types of components. These components attempt to distill the visual representation of HTML's many elements into a few intuitive types that can be manipulated using consistent, intuitive interactions.

The hierarchy and ordering of each component should always be respected whenever the content is presented.

### Blocks

Most larger areas of content are organized into blocks. Blocks can be both ordered and nested.

* Blocks can be both ordered and nested.
* Blocks can appear at the same hierarchical level as raw content, inlines, and other blocks.
* Blocks can be nested within inlines.

### Inlines

Elements that apply context to a selection of text are represented as inlines. 

* Inlines can be both ordered and nested.
* Inlines can appear at the same hierarchical level as raw content, blocks, and other inlines.
* Inlines can not have blocks nested within them.

### Raw Content

Raw content is the most basic form of a content type. It contains no HTML elements within it. A string of characters is an example of raw content.