# PROJECT XANADU, THEN AND NOW

Theodor Holm Nelson, Founding Designer, Project Xanadu®

Trademark note: The code is open source, but the name is not.  See appendix for options we suggest.

For over fifty years the Xanadu project has striven for a new and different world— different then, and different now.  Many ideas of the current computer world were original with the Xanadu project — hypertext, hypermedia, micropayment, the ISP (storing and serving content as a business), and of course the World Wide (see history section).  There remains one main idea that we still fight for, still unfulfilled— VISIBLE CONNECTION BETWEEN PAGES.

![](http://xanadu.com/ptf1.png)

This is the main part of our design that the Web left out (and indeed prevents— see section 2).

This is a LITERARY concept, not intrinsically technical.  

Many writers see immediately that they need this, whereas technical people often do not.  (Our technicalities are far from what the rest of the technical world thinks about.)

Our current Working Version: "Xanward".  (Rather than numbering our versions, each Xanadu redesign gets a new name.)

### CONTENTS OF THIS WHITEPAPER

1.  OUR INITIAL UNIFIED DESIGN
2.  RELATION TO THE WORLD WIDE WEB
2.  (OPTIONAL)  Further Xanadu History
3.  CURRENT OBJECTIVE: PARALLEL DOCUMENTS.
4.  The Viewer and Editor
5.  THE STRUCTURES UNDERNEATH
8.  The Xanabase installable, for downloading and publishing
9.  FURTHER DETAILS

Appendix: Other terms to use

### 1. OUR INITIAL UNIFIED DESIGN

Our design in 1979 (now called Xanadu Classic) included documents, versioning, links, and a system of servers.

Our documents would allow jump-links (the one-way connections now called hyperlinks), but also show visible connections between pages when desired.

HERE'S HOW IT WORKED: content was kept clean of markup, for shared re-use.  All markup and connection was handled by links.  A link connected specific characters.  There would be many types of link.

DELIVERY: A document was not delivered as a lump file (like today's .txt, .doc files), but as a list of content characters and links to connect and format them.  

COMMERCE: Content could of course be given out free. However, in order to facilitate a viable publishing system, publishers of content could require a very small payment per character (for which we coined the term "micropayment").  Content not paid for would not arrive.  We considered this fair and libertarian.

PUBLICITY PROBLEMS: few bystanders recognized the unity and integrity of the design— people could not imagine jump-links (let alone visible connections), people objected to payment, etc.

IMPLEMENTATION FIASCO: backed by Autodesk, we were committed to delivering Xanadu Classic in calendar year 1988, which would have been before even the initial proposal for the World Wide Web.  However, after a change in management, the team attempted to redesign the system, which continued for several years, and we lost the time advantage which would have shown the world parallel pages.

Once the Web was in place, parallel pages became extremely difficult to implement.

### 2. RELATION TO THE WORLD WIDE WEB

We consider world-wide hypertext to have been our idea, in our many publications from the 1960s on.

In his original proposal for the World Wide Web (1989), Tim Berners-Lee wrote:

> "There are few products which take Ted Nelson's idea of a wide 'docuverse' literally by allowing links between nodes in different databases." — http://www.w3.org/History/1989/proposal.html

However, the next year, instead of calling it "Ted Nelson's idea of a wide docuverse", he called it the World Wide Web.

Nevertheless, our relations with Berners-Lee have been cordial, with meetings in Sausalito, Lexington, Tokyo and San
Francisco.

However, the Web cannot do what we believe in.

###  4. PARALLEL DOCUMENTS

Our objective is to give you a world of parallel documents, allowing visible connections (which you may follow and create yourself).

A xanadoc can be a single page, offering links, or a Flight— a group of pages with parallel connections.

Visible connections are what distinguish Xanadu documents— xanapages and flights multiple xanapages— fom any other text system.  

This is intended to be a new literary genre, simple but powerful, that generalizes sequential text, with—

 * sequential texts (vertical)
 * visible connections (horizontal)

It will be a new form, for users who want to

 * read connected documents
 * connect documents
 * see sources
 * collage
 * comment

Parallel pages will show bridges (beams or lines) to—

 * content that authors have linked
 * identical source content (transclusions)

##### A SIMPLE LITERARY CONCEPT, DEEP ISSUES

This is a literary document form— requiring both a data structure and system of presentation.

Gutenberg implemented a simple literary concept— movable type— but it required great technical underpinnings—finding the right metal to melt into the molds, and the right ink to stick to that metal.

While simple, it requires technicalities.

##### THE CURRENT PROJECT ("XANWARD")

The objective of the current project is to make it possible for anyone to publish and download parallel pages from anywhere on the Internet— without the downloading restrictions of the Web browser.

##### The Structure of Data 

Just as in Xanadu Classic, a xanadoc is assembled from raw content.  The raw content has no embedments or metadata.

The raw content may be in principle stored anywhere on the net.

This content is then overlaid with xanalinks, which provide connection, formatting
 and other relations.

The xanalinks may in principle be stored anywhere on the net.

### The Viewer and Editor

A xanapage contains sequential text of any length.

A xanapage can appear alone or in a flight of side-by-side pages.

To see a xanapage, you will need a xanaviewer.

The xanaviewer assembles xanadocs and presents them, allowing — 

 * link showing and following, within a document or between documents
 * following connections to sources (transclusions), either local (identities within current pages) or to original sources.

##### Keystroke functions

The user can use keystrokes to travel between pages (mouse functions will come later).

The functions are—

  * show particular local link
  * show particular external link
  * show all local links
  * show all external links

STEP ACROSS

  * local links
  * external links

SHOW ALL

  * local transclusions
  * external transclusions

STEP ACROSS

  * local transclusions
  * external transclusions

##### TEXT EDITOR

The authoring user will be able to edit, add or remove pages.

##### LINK EDITOR

The link editor will allow the user to open successive xanapages and select link types and facets.

There will be a stored definition of available link types and their facets, for easy selection by users.

Also a "done" button.

##### OTHER POSSIBLE INTERFACES

In principle we might provide an API allowing users to create other interfaces to these xanaviewer functions.

###  STRUCTURES UNDERNEATH

We need to represent parallel pages and their connections.  First we will discuss the pages, then the connections.

##### 1.  Edit Decision List

An author creates a xanapage in what seems to be an ordinary text editor, but it is not kept as a file, as in conventional word processors. The page is internally represented as a list of directions for making that page— a list of content and links to apply.

These are combined in a list, combined in a list, called an EDL (Edit Decision List, a Hollywood term for assembling movies— but it's the same process).

The network address of the EDL is the address of the document.

Why?  For various reasons.  For instance, the clean content can be used and referred to by anyone.

The EDL is a list of—
 - pointers to clean content, somewhere on the net
 - links to apply (xanalinks)— for connecting, formatting and more.

The EDL tells what content to bring in
 (specified as spanpointers)
 and what xanalinks to bring in
 (tables of connection).

The address of a xanadoc is the address of its EDL.

Content has no markup or embedments
 and so can be used many ways.

All presentational aspects are handled by xanalinks.

##### 2. The spanpointer

The content in the EDL is represented by spanpointers.

A spanpointer specifies the content— what characters to bring in.  Example:

```
span: http://hyperland.com/xuCambDemo/J.Ineffable.txt,start=299,length=343
```

This tells the system to bring in a span of characters from that textfile, beginning with the 299th character.  (A total of 343 characters.)

##### 3. The Xanalink In General

The xanalink is a table.

Since we do not embed anything in the data, the xanalink must represent not just connections, but other relations as well.

Xanadu document design is based on the xanalink and its varieties.

A xanalink may specify a

 - relation
 - property
 - connection
 - arrangement
 - format

There will be many types of xanalink; initially we will demonstrate only a few, especially

 - "typeless" link
 - comment link
 - flight link, which brings in multiple pages

##### 4.  Xanalink as a Table

A xanalink has—

 - a network address
 - an ID
 - a type definition
 - FACETS, which specify its parts.
  For example a "comment link" has a facet for
      - what is commented on
      - the content of the comment itself

In turn, a facet may point at more than one thing—
 for instance, a comment may point to several portions of different pages— and these we call "arms" of the facet, since they all have the same meaning.

##### 5.  DESIGN OVERLOAD OF THE XANALINK

Because we embed nothing in the data, Xanalinks must represent 

 - connections
 - metadata
 - markup
 - current states

##### Example: The Flight Link

A flight is maintained as a list of xanapages.

Technical trick: each flight has a "mainpage", which defines it, and cannot be the mainpage of any other flight.

Simplified example:
```
 xanalink type: flight
 facet mainpage = pageID
 facet otherpage = pageID
 facet otherpage = pageID
 facet otherpage = pageID
 …
```
##### Example: The Layout Link

A layout link specifies how to arrange the pages of a flight.  It specifies a flight link, and gives parameters for each page.

In this regard it is used to maintain what programmers call "state".

### 6.  THE  XANABASE (in open source)

We are beginning with the xanaviewer, but of course our intention is much broader.

We want to give you a system that will download xanadocs from anywhere (unlike the Web browser, with many restrictions).  We want you to be able to publish xanadocs anywhere on the net that you have permission.

This will require an installable application, which we call the Xanabase.

The Xanabase will be written in Python, but will require separate compilations for Mac, Windows and Linux.

Its parts are

 - THE XANAVIEWER (eventually to include an editor)
 - THE FETCHER (to bring parts from anywhere)
 - THE PUBLISHING MODULE— (to place content, EDLs and xanalinks anywhere— can't call it Publisher,  since that's a person).

### 7.  FURTHER DETAILS, FOR PARTICIPANTS

What we are attempting is a small part of a much larger vision.

Putting the system into open source, with a sharable framework, will allow others to add functionality.

##### WHAT WE NEED
An editor, of course, with extendable functionality.

##### ADDITIONAL DATA TYPES— easy in principle.
This is one of the reasons for putting this in open source.

We are concentrating on text because it is the hardest,
 and least understood, by the world.

In principle any type of raw content may be included
 in a xanadoc EDL.

However, we are beginning with text,
 since  it is the most fundamental and controversial,
although in principle we can have

 - pictures and subpictures [there is a transclusible subpicture W3C standard]
 - audio
 - video
 - pdf snippets [horizontal sections]

##### THE WEB AND XANADOCS

IT WOULD BE NICE to allow web pages as sourcedocs, deconstructing the Web page, but that's a lot more work— what we are attempting right now is hard enough.

A web page can point to a xanadoc, and a xanadoc can point to a Web page, but of course in neither case can we see the visible connection.

### n.  TRADEMARK NOTICES

Note that "Xanadu" is the personal (and paid-for) registered trademark of Ted Nelson, as is the Flaming-X symbol.  Please leave those trademarks to the originators and his successors.

Anyone else using these software designs is asked not to use these trademarks.  Other terms beginning with "xana-" are not trademarked and may be used freely by others, though we hope with our same meaning.

The following are NOT trademarked:

 * xanalink
 * xanapage
 * xanaflight
 * xanadoc

Many other terms (xanalogical, xantic ...) are freely available.  "Nelson document" has been proposed by Jason Scott for parallel pages with visible connections. This is not a trademark.