# PROJECT XANADU, THEN AND NOW

Theodor Holm Nelson, Founding Designer, Project Xanadu®

Trademark note: The code is open source, but the name is not.  See appendix for options we suggest.

For over fifty years the Xanadu project has striven for a new and different world-- different then, and different now.  Many ideas of the current computer world were original with the Xanadu project, including the Web (see history section).  There remains one main idea that we still fight for, still unfulfilled-- VISIBLE CONNECTION BETWEEN PAGES.

![](http://xanadu.com/ptf1.png)# 

This is the main part of our design that the Web left out (and indeed prevents-- see section 2).

This is a LITERARY concept, not intrinsically technical.  

Many writers see immediately that they need this, whereas technical people often do not.  (Our technicalities are far from what the rest of the technical world thinks about.)

Our current Working Version: "Xanward".  (Rather than numbering our versions, a Xanadu redesign gets a new name.)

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

COMMERCE: in order to facilitate a viable publishing system, publishers of content could require a very small payment per character (for which we coined the term "micropayment").  Content not paid for would not arrive.  We considered this fair and libertarian.

PUBLICITY PROBLEMS: few bystanders recognized the unity and integrity of the design-- people could not imagine jump-links (let alone visible connections), people objected to payment, etc.

IMPLEMENTATION FIASCO: backed by Autodesk, we were committed to delivering Xanadu Classic in calendar year 1988, which would have been before even the initial proposal for the World Wide Web.  However, after a change in management, the team attempted to redesign the system, which continued for several years, and we lost the time advantage which would have shown the world parallel pages.

Once the Web was in place, parallel pages became extremely difficult to implement.

### 2. RELATION TO THE WORLD WIDE WEB

We consider world-wide hypertext to have been our idea, in our many publications from the 1960s on.

In his original proposal for the World Wide Web (1989), Tim Berners-Lee wrote:

> "There are few products which take Ted Nelson's idea of a wide 'docuverse' literally by allowing links between nodes in different databases." — http://www.w3.org/History/1989/proposal.html

However, the next year, instead of calling it "Ted Nelson's idea of a wide docuverse", he called it the World Wide Web.

Our relations with Berners-Lee have been cordial, with meetings in Sausalito, Lexington, Tokyo and San Francisco.  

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

Gutenberg implemented a simple literary concept— movable type— but it required great technical experimentation, finding the right metal to melt into the molds, and the right ink to stink to that metal.

Similarly, our simple literary concept

This is a literary document form— requiring both a data structure and system of presentation.

##### ANYONE, ANYWHERE

The objective of the current project is to make it possible for anyone to publish and download parallel pages from anywhere on the Internet— without the downloading restrictions of the Web browser.

##### THE STRUCTURE OF DATA 

Just as in Xanadu Classic, a xanadoc is assembled from raw content.  The raw content has no embedments or metadata.

The raw content may be in principle stored anywhere on the net.

This content is then overlaid with xanalinks, which provide connection, formatting
 and other relations.

The xanalinks may in principle be stored anywhere on the net.

### 5. The Viewer and Editor

A xanapage can appear alone or in a flight of side-by-side pages.

To see a xanapage, you will need a xanaviewer.

The xanaviewer assembles xanadocs and presents them, allowing
 * link showing and following, within document or between documents
 * following connections to sources (transclusions), either local (identities within current pages) or to original sources.

##### Xanaviewer interface for connections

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

The user will be able to edit or add pages.

##### LINK EDITOR

The link editor will allow the user to open successive xanapages and select link types and facets.

There will be a stored definition of available link types and their facets, for easy selection by users.

Also a "done" button.

##### Other possible interfaces

In principle we might provide an API allowing users to create other interfaces to these xanaviewer functions.