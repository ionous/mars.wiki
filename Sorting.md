== Sorting ==

=== Related Work ===
Inform has two kinds of sorting: one for tables, one for lists;
both mutate.

Dart sorts lists and not streams.

`indexeddb` allows you to create a sorted index, and then walk the index.
[ which, presumably, is like a list of references ]

`sql` lets you "order by" a query, which presumably can do whatever it want --
ex. copy in memory.

*Thoughts*:
* the "two types" for inform, will likely play out here in mars as well: we need "sort a bunch of objects by key", and "sort a list of text"
* mutate id imagine is the most efficient; but, i dont like implicit side-effects, and it doesnt really work for streams and generators.
* both indexedb, and sql force you to sort up front: the ability to sort is emedded -- not in the walking -- but in the access to walking.
* if you had a "Sort" or "Filter" command etc, you might be able to suss out under the hood what kind of source the stream was: a literal, a db table, etc.

== Implementation Options ==

* a declarative index in script
* options to Get*Stream() in native commands
* new native commands to sort which take evals

=== Declarative index ===
the "sorted view of x" exists.

in the room contents case, i wanted a list of room contents sorted by name.

the "rooms" have "view" called "sorted contents" sorted by "name"

for lists dynamic lists, if you need them, perhaps you similarly declare them up front, and then you put things in them.

there's a whole mechanism of things you dont currently have:

1. interface to declare,
1. source entries,
1. compiler test that the referenced list exists, and that the sort key exists in in the referenced list's type, etc.
1. the property? or property options to do the sorting.

theres also a downside to this method --
`sql` "order by" is temporary, as is `indexeddb` "index" ( re: garbage collection )

a declaration would be permanent. **mitigation?** you could perhaps garbage collect manually, hasnt been used in three turns, or the like. you could pre-declare views as permanent or transient.

it means youd probably want something more like sql where yes, you can have an index, but you can also order by via native commands.
