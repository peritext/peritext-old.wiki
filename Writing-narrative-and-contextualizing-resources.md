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

Hyperlinks statements (e.g. ``[link](http://example.com)``) are used to specify ``inline`` contextualizations (e.g. ``[contextualization](@resource)``).

Image statements (e.g. ``![My image](http://example.com/image.jpg)``) are used to specify ``block`` contextualizations (e.g. ``![contextualization](@resource)``).

### Note on media-related and URL resources : outside web should always be 2 clicks away

**The "regular markdown's hacked" proposed by peritext-flavoured markdown induces that it is impossible to reference an image, a video, or even an external link in a Peritext document without having it referenced (and documented) as a resource elsewhere.** This is a strong and conscient design choice to enforce rigorous references encoding.

# Smart contextualization

Another goal of Peritext is to infer as much *implicit semanticity* as it can from the input markdown content. 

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