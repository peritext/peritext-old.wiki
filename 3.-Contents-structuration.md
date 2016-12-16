Peritext presents a two-level file structure in which the root corresponds to the entire document (book/thesis/monograph) and subfolders correspond each to one section (chapter, article, ...).

**During the flatfile-to-peritext transformation process**, all sections (root and subsections) are gathered in one flat array of sections. Each section contains informations about its relations to other sections (child or parent section, preceding section, ...).

# Types of folders

There are two types of folders :
* those that **don't start** with a ``_`` are content folders
* those that **do start** with a ``_`` are plugin folders

## Plugin folders

They can be either at the root of the document, or inside a section, if they are specific to this section.

They are plugins that deal with the look of the document or section. They can be either :
* css styles
* react components : they correspond to additional/alternative ways to display figures or even main content (todo)
* templates (todo)

By default, plugins follow the inheritance process : if a css style plugin is applied to some section, it will be inherited by its children sections unless they have their own plugin ; in that latter case, child's plugin always override inherited plugin.

## Content folders

Content folders *must* contain two types of files :
* ``.md`` files, which feature markdown content
* ``.bib`` files, which feature pseudo-BibTeX content

## Section's narrative is written in peritext Markdown files

Markdown is a flexible format for describing html-like narratives with a lightweight syntax that makes them readable without interpretation.

Peritext uses most of the basic specification of markdown, except it modifies the interpretation of hyperlink notations (``[]()``) and image notations (``![]()``) for its specific purpose (see contextualization section - todo).

Peritext section's contents are represented by one or several files in markdown format, ending with the ``.md``extension.

Here is how peritext markdown interprets the ``.md``files present in a section folder :

1. **peritext resolves the ``${include}`` statements present in the ``.md``files of the folder (example: ``${include:intro.md}``) which allow to embed the content of a markdown file inside an other
1. **peritext looks up for a ``content.md``file which will be the entry point of contents.**
1. **peritext resolve remaining .md files** (neither ``content.md``, nor already included through ``include``statements) by concatenating them in the alphabetic order of their file name

## Section's metadata, resources and contextualizers are written in peritext BibTeX files

BibTeX is a language developed for the LaTeX project in order to describe bibliographic resources. It is lightweight and easily learnable, and outputed by most of the bibliography-management systems. Therefore Peritext uses BibTeX as the format to describe the resources of a document, but also extends it to other means, as a generic way to express all the documents' information which does not deal directly with the document's narrative.

In peritext BibTeX objects can describe several categories of objects :

* **peritext sections metadata** : each BibTeX object of which filename begins with ``peritext`` (e.g. : ``peritextbook``) is a description of the current section-folder metadata (e.g. : author, title, keywords, ...)
* **peritext resources description** : bibliographical records, static or dynamic data source description, entity description, etc.
* **peritext contextualizers description** : bibtext format is used to describe a reusable set of contextualization parameters to apply to resources along the document contents


Example of a BibTeX object representing the metadata of a section folder:

```BibTeX
@peritextbook{mybook,
  title = {A good book about data},
  author = {{Incredible}, Jim},
  keywords = {horror, romance, science-fiction},
  date = {1998},
  language="en",
  abstract="Alice is sitting with her sister outdoors when she spies a White Rabbit with a pocket watch. Fascinated by the sight, she follows the rabbit down the hole. She falls for a long time, and finds herself in a long hallway full of doors. There is also a key on the table, which unlocks a tiny door; through this door, she spies a beautiful garden. She longs to get there, but the door is too small. Soon, she finds a drink with a note that asks her to drink it. There is later a cake with a note that tells her to eat; Alice uses both, but she cannot seem to get a handle on things, and is always either too large to get through the door or too small to reach the key."
}
```


Example of a BibTeX object representing a resource:

```BibTeX
@tabularData{temporal_data,
  url="@assets/timeline_data.csv",
  title="cool data"
}
```

Example of a BibTeX object reprenting a contextualizer:

```BibTeX
@contextualizer{cool_timeline,
  type="timeline",
  title={My cool timeline},
  layer={dates=@res1.data.dates,title=hello ça va,labels=@res1.data.labels},
  layer={dates=@res1.data.dates,labels=@res1.data.labels}
}
```

A section's bib contents can be represented by a single ``.bib``file or by several (separating for instance, metadata, resources, and contextualizers descriptions in different files). It does not matters to peritext, as it concatenates them all.

## Contents ordering and sections hierarchization

See metadata documentation (todo).

## Contents metadata populating system

See metadata documentation(todo).

## Let's sum it up

Example of data structure from contentRoot:

```
.
+--meta.bib
+--content.md
+--chapter 1
|   +--meta.bib
|   +--content.md
+--chapter 1 part 1
|   +--meta.bib
|   +--content.md
+--chapter 2
|   +--meta.bib
|   +--content.md
```

Please note that **no matter contents hierarchy, contents have always one level of subfolders**. Sections nesting (e.g. "Chapter 1.1") is not handled by folders structure but by the metadata of sections.

This choice has been made to avoid to force a tree-like all-hierarchical structure to contents. Complex hierarchies can nonetheless be used through metadata. For more information see the metadata documentation (todo).