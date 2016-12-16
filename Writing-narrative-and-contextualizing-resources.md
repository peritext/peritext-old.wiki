# The peritext-flavoured markdown

Peritext is grounded on a popular language for writing html-like contents named `markdown`.

Check out [John Gruber's specification](https://daringfireball.net/projects/markdown/) to know more about it.

Peritext tends to be as simple and standard-compliant as possible by following the markdown standard specification.

The following describes how markdown is extended to fit rigorous and media-rich scholarly composition practices.

# Writing contextualizations

Peritext's documentary specificity lies in the distinction it makes between resources used in a document and the ways to present them in the contents. This is called the **Resource-Contextualizer-Contextualization model*.

If you are not familiar with that aspect of Peritext please check the [wiki section about RCC model](https://github.com/peritext/peritext/wiki/RCC-model-explained) before going further.

In a peritext document, writers include **contextualizations** representing the binding between a resource and a specific way to contextualize it. Contextualizations are expressed using existing features of the regular markdown language made available by the fact that they are not relevant anymore inside the RCC model (namely, hyperlink syntax and image syntax).

## Inline and block contextualizations

Peritext allows to distinguishes two *status* for contextualizations : *inline* contextualizations which will result in contextualizations that are secondary to the narrative sequence (e.g. citation of a book or an image inside a sentence) and *block* contextualizations which refer to contextualizations to embed directly inside the narrative sequence (e.g. an image ending or begining a section).

Hyperlinks statements (e.g. ``[link](http://example.com)``) are used to specify ``inline`` contextualizations (e.g. ``[contextualization](@resource)``).

Example of inline contextualization :

```
As says [Victor Hugo](@hugo-miserables) himself in the first edition of the work, this is not acceptable.
```

Image statements (e.g. ``![My image](http://example.com/image.jpg)``) are used to specify ``block`` contextualizations (e.g. ``![contextualization](@resource)``).

Example of block contextualization:

```
![This figure shows the first cover of the book](@image-2)
```

### Note on media-related and URL resources : outside web should always be 2 clicks away

**Peritext-flavoured markdown does not allow to reference an image, a video, or even an external link in a Peritext document without having it referenced (and documented) as a resource elsewhere.** This is a strong and conscient design choice to enforce rigorous references encoding.

## Contextualizers

By default, each contextualization can provide a default way to display a resource inside the narrative, which is inferred by the type of resources to be provided. For instance, a dataset resource will spontaneously be displayed as a table and a book resource as a bibliographic reference, if not specified otherwilse.

But where the RCC model takes its full measure by integrating the notion of  contextualizers, which allow to specify how to contextualize a specific resource in a specific situation (page number for a book contextualization, specific time boundaries for a timeline visualization, ...).

Contextualizer-related information will be specified by adding expressions within brackets ``{}`` after a contextualization :

```
As says [Victor Hugo](@hugo-miserables){/*contextualizer instruction*/} himself in the first edition of the work, this is not acceptable.

![This figure shows the first cover of the book](@image-2){/*contextualizer instruction*/}
```

That said, let's dig into the different ways to precise how to contextualize a resource inside the narrative.

### Explicit reusable contextualizers in bib files

Contextualizers can be specified in ``.bib`` files as ``@contextualizer`` objects (and therefore used several times). They are written in plain bibTeX syntax, and must be provided a id.

Example :

```
@contextualizer{timeline,
  type="timeline",
  title={My cool timeline},
  layer={
    dates=@res.data.dates,
    title=hello ça va,
    labels=@res.data.labels
  },
  layer={
    dates=@res.data.dates2,
    labels=@res.data.labels2}
}
```

Specifying an explicit contextualizer will allow to apply it to one or several contextualizations along a narrative. Example of reuse of our ``@cooltimeline`` contextualizer:

```
As we can see in [the the timeline](@tabularData){@cooltimeline}, it is clear that they are right.
```

### Contextualizers overload

Explicitly named contextualizers can be *overloaded* on top of existing contextualizers (example: pointing to a different timestamp in a video) - these are *one-shot* contextualizers built on the basis on a reusable contextualizer.

Overloaded contextualizers are contextualizers created as modified copies of an explicit contextualizers.

This syntax is particularly aimed at enabling authors to present successive slightly different presentations of a resource along their text (in order to, for instance, show several periods of time or geographical zones covered by the resource), through a series of contextualizers overload. These typically cover argumentations in which the author provides a "journey" through a resource's contextualization, such as a map, timeline or a book.

In this case, contextualizer's id is called, and then followed with overloading parameters.

Let's say we have the following ``.bib`` content :

```
@tabularData{temporal_data,
  url="cool_url",
  format="csv",
  title="cool data"
}

@contextualizer{cooltimeline,
    type="timeline",
    layer={dates=@res.data.dates,labels=@res.data.labels},
    caption="This is a cool timeline",
    startat="2012-20-01",
    endat="2012-30-01"
}
```

Overloading this contextualizer could look like that in a ``content.md`` file :

```
As we can see in [the the timeline](@tabularData){@cooltimeline, endat="2012-15-02"}, it is clear that they are right.
```

Here the original timeline contextualizer ends at 2012-30-01, but is *overloaded* at contextualization to end at 2012-15-02.

**The principle of overloading allows therefore to "nest" contextualization descriptions in order to perform "contextualization travelling" sequences.**

Yet another example of "data journey" use case :

```
If we look at a [timeline](@csv_file){@timeline}, we can have a global look at the events of this period.

The [ninethinth](@csv_file){@timeline, start="1800", end="1900"} century is very tough.

But the [twentieth](@csv_file){@timeline, start="1900", end="2000"}) is even worse.

The [twenty-first](@csv_file){@timeline, start="2000", end="2100"}) has gone better.
```

### Entirely implicit contextualizers

When no contextualizer information is attached to a contextualization, an implicit contextualizer can also instanciated :

* its type is infered from the contextualized resource's type
* it is populated with default values provided by the contextualizer's type (see below)

Example :

```
As we can see in [the book](@thebook), it is clear that they are right.
```

Will provoke the instanciation of the implicit contextualizer :

```js
{
    id : "implicitContextualizer1",
    type : "citation"
}
```


These are *one-shot* and *fully implicit* contextualizers.

### Partial contextualizers

Contextualizers can be specified on-the-fly just after a contextualization assertion - these are *one-shot* contextualizers and they can be *partially implicit* (for instance, not specifying their contextualizer type : in this case conceptualizer is infered from the resource's type).

On-the-fly contextualizers are un-named contextualizers that just attach some extra info to the default contextualization params.

On-the-fly have **no explicit id** even if they are given one by Peritext engine. All the default params are applied if not specified otherwise.

This is typically usefull for most used contextualizations, such as bibliographic references.

Example of an on-the-fly contextualizer, specified inline in ``content.md`` just after the contextualization assertion : 

```
As we can see in [the the timeline](@tabularData){
    type="timeline",
    dates=@res.data.dates,
    labels=@res.data.labels
}, it is clear that they are right.
```

Another example, even more partial :

```
There can be a reference to the same book when the author writes that[it cannot continue like that](@my_book){pages="22-23"}.
```

## Contextualizers syntax

### Principles

Contextualizers are a set of params referencing how to use the data concerning specific resources to build a contextualization. Therefore **they are not related to a resource in particular, but have an abstract relationship with the resources they will be applied to**.

Therefore, two types of information can be provided to contextualizers :
* contextualization-specific information, such as, for instance, the title to give to specific contextualizations
* resource-specific information, through the use of an abstraction pointing to resource props

### Nesting

Contextualizers informations can be nested for some contextualizers types needs, like timelines.

For that, nested properties are specified within ``{}`` brackets.

Example :

```
@contextualizer{cool_timeline,
  type="timeline",
  title={My cool timeline},
  layer={
    title="First data layer",
    dates="@res1.data.sendersDates",
    labels="@res1.data.senders"
  },
  layer={
    title="Second data layer",
    dates="@res2.data.receiversDates",
    labels="@res2.data.receivers"
  }
}
```

## Notes about peritext-flavoured markdown conversion to html

Another goal of Peritext is to infer as much *implicit semanticity* as it can from the input markdown content. The html output by Peritext makes the best use of html5 tags and microformats, which are a way of specifying to non-human users what kind of entities and information are represented by some html contents.

This is done first through html outputs and microformats : when we know a piece of content must be a person (for instance, if it refers to the author of a reference or a person glossary entry), its html representation is systematically enrichied with [person-related microformat](http://schema.org/Person microformat).

Concerning Academic publishing, one of the most important practices of scholarly composition is also quotation and citation practices. In this sense, Peritext tries to be smart about quotes and blockquotes directly followed by bibliographic resources contextualizations.

Examples :

This peritext assertion :

```
When Martin writes ["it should not be done"](@martin_change_2002){pages="12-13"}

```

Will translate to :

```
When Martin writes <q>it should not be done</q><cite>(Martin, 2012, pp. 12-13)</cite>
```

This peritext assertion :

```
> digital must be unpacked
![](@berry_understanding_2012){page:12}

```

Will translate to :

```
<blockquote class="short-quote" author="David Berry" quote-id="berry_understanding_2012" quote-pages="12">
digital must be unpacked
</blockquote>
```

Therefore Peritext allows for a very high quality of html semanticity while exposing to users a very light syntax to write their narratives.

# Files inclusions

Finally, peritext-flavoured language allows to manage writing strategies consisting in separating contents into several files, by proposing a syntax to include in a markdown file's contents the data of another one.

This is done with the `${include}` syntax which reads as follows :

```
${include:subpart}
```

For instance, let's say I want to include the contents of a `foreword.md` file inside my `introduction.md` file, I will write :

```
# Introduction

# Foreword

${include:foreword.md}
```