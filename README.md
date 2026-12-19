# jsonpath

JSONPath for [Sharp](https://github.com/AndroDevcd/Sharp): pick values out of a JSON document with a path, as
[RFC 9535](https://www.rfc-editor.org/rfc/rfc9535) defines it - all of it: the root `$`, the current node `@`, name,
wildcard, index, slice and filter selectors, the descendant segment `..`, filters with comparisons, `&&` `||` `!`
and existence tests, the five functions `length()`, `count()`, `match()`, `search()` and `value()` (with I-Regexp,
[RFC 9485](https://www.rfc-editor.org/rfc/rfc9485)), and the normalized path of every result. A port of
[python-jsonpath](https://github.com/jg-rp/python-jsonpath) in its RFC 9535 mode. Written entirely in Sharp; the
values are std.data's `json_value`.

It passes the whole [JSONPath Compliance Test Suite](https://github.com/jsonpath-standard/jsonpath-compliance-test-suite):
753 of 753 cases (every valid selector gives the expected values, in the expected order or one of the allowed orders,
with the expected normalized paths; every invalid selector is refused).

## Install

```
hone install github.com/androdevcd/jsonpath
```

```
import ( jsonpath )
```

Needs Sharp 0.8.0 or newer.

## Use

```
import ( std.data, jsonpath )

def main() {
    doc := json.parse(`
        {"users": [
            {"name": "Ada", "email": "ada@example.org", "age": 36, "tags": ["math", "engines"]},
            {"name": "Alan", "email": null, "age": 41, "tags": ["logic"]},
            {"name": "Grace", "email": "grace@example.org", "age": 45, "tags": []}
        ]}
    `);

    foreach(name in jsonpath.find_all(doc, "$.users[*].name")) {      // every match: list<json_value>
        println(name.as_string());                                     // Ada, Alan, Grace
    }

    email := jsonpath.find(doc, "$.users[0].email");                   // the first match, or null
    println(email?.as_string() ?: "no email");                         // ada@example.org

    older := jsonpath.find_all(doc, "$.users[?@.age > 40 && length(@.tags) > 0].name");
    println(older.size());                                             // 1 (Alan)

    mailed := jsonpath.find_all(doc, "$.users[?match(@.email, '.*@example[.]org')].name");
    println(mailed.at(1));                                             // "Grace" (a json_value prints as JSON)

    println(jsonpath.find_all(`{"a": {"b": 1, "c": [2, 3]}}`, "$..*").size());   // JSON text works too: 5

    // the expert's door: read the path once, run it on many documents, with places
    tags := jsonpath.of("$.users[?count(@.tags[*]) >= 1].tags[-1]");
    foreach(node in tags.locate(doc)) {
        println(node.path() + " = " + node.value() + "  (" + node.pointer() + ")");
    }

    try {
        jsonpath.of("$.users[0");
    } catch(bad: jsonpath_exception) {
        println(bad.get_message());
        println(bad.position);
    }
}
```

prints

```
Ada
Alan
Grace
ada@example.org
1
"Grace"
5
$['users'][0]['tags'][1] = "engines"  (/users/0/tags/1)
$['users'][1]['tags'][0] = "logic"  (/users/1/tags/0)
jsonpath: expected ',' or ']' at column 10 of "$.users[0"
9
```

The front door is two functions: `jsonpath.find_all(doc, path)` (a `list<json_value>`, empty when nothing matches)
and `jsonpath.find(doc, path)` (the first match, or null; a JSON `null` that is found is a `json_value` whose
`is_null()` is true). Both, and `locate`, take the document as a `json_value` or as JSON text, which is parsed first
(as python-jsonpath's `findall` takes a dict or a string) - one name each, the input in either form, so a script
that holds text needs no `json.parse` line. `jsonpath.is_valid(path)` answers whether a path is valid.

The expert's door:

- `jsonpath.of(path)` reads a path once and gives a `jsonpath_query` with `find_all(doc)`, `find(doc)`,
  `locate(doc)`, `is_singular()` (only names and indexes) and `parts()` (the segments, for code that walks the
  query). Use it when a path runs in a loop: the path is not read again. A query is not changed by running it, so
  one query can be shared by threads.
- `locate` gives `jsonpath_node`s: `value()`, `path()` - the normalized path of RFC 9535 section 2.7,
  `$['store']['book'][0]` - and `pointer()`, the JSON Pointer (RFC 6901), `/store/book/0`.
- A path that is not valid throws `jsonpath_exception` (a `parse_exception`) with `reason`, `position` (from 0)
  and the message `jsonpath: <reason> at column <n> of "<path>"`.
- `iregexp.is_valid(pattern)`, `iregexp.whole(pattern)` and `iregexp.anywhere(pattern)`: RFC 9485 patterns checked
  and turned into std.text `regex` objects (in UTF-8 mode, so `.` is one character; `\p{Lu}` is Unicode's
  category; `^` and `$` are plain characters).
- `jsonpath_parser` (the path into `jsonpath_segment`, `jsonpath_selector` and `jsonpath_expression`) and
  `jsonpath_run` (one run over one document) are public too.

The values found are the document's own, not copies: changing one changes the document.

What a path can say, in short:

| | |
|---|---|
| `$` | the root |
| `.name`, `['name']`, `["name"]` | a member (quoted names take `\'`, `\"`, `\\`, `\/`, `\b \f \n \r \t`, `\uXXXX`) |
| `[0]`, `[-1]` | an element; a negative index counts from the end |
| `[1:5]`, `[::2]`, `[::-1]` | a slice: start, end, step |
| `*`, `.*`, `[*]` | every member or element |
| `['a', 0, 1:3]` | several selectors; the results in the order of the selectors |
| `..name`, `..*`, `..[0]` | the node and everything below it |
| `[?@.price < 10]` | a filter: `==` `!=` `<` `<=` `>` `>=`, `&&` `\|\|` `!`, `( )`, numbers, strings, `true` `false` `null` |
| `[?@.isbn]`, `[?!@.isbn]` | there is / is not such a member |
| `$` and `@` in a filter | the root, the node being tested |
| `length(v)` | the characters of a string, the size of an array or object |
| `count(@.*)` | how many nodes a query selects |
| `match(v, 'I-Regexp')`, `search(v, 'I-Regexp')` | the whole string matches; a part of it matches |
| `value(@..x)` | the value of a query that selects exactly one node |

The standard's rules hold: `<` compares only numbers with numbers and strings with strings, two missing values are
equal, a function's result must fit where it is used (`$[?length(@)]` and `$[?match(@, 'a') == true]` are refused), and a
query used as a value must select at most one node.

## Tests

```
sharpc -P <this folder> -tests -run
```

25 tests in the groups `jsonpath.compliance` (the compliance suite: one test per file of the suite - basic, filter,
index selector, name selector, slice selector, the five function files and the five whitespace files - each naming
every case that fails; 753 cases, all pass), `jsonpath.api` (RFC 9535's bookstore examples, the README's calls,
normalized paths and pointers with escapes, the exception's reason and position, a document 20000 levels deep) and
`jsonpath.iregexp` (what is an I-Regexp and how a pattern matches). The suite's `cts.json` travels in `tests/data/`
with its license and is carried into the test program with std.io's `@embed`.

## What is not here

python-jsonpath goes beyond RFC 9535 when it is not in strict mode. This port is the standard only; these are left
out:

- **Non-standard syntax**: the keys selector `~` and `[~?...]`, the current key `#`, the filter context `_`, the
  pseudo root `^`, singular queries as selectors (`$.a[$.b[1]]`), the `in` / `contains` membership operators, the
  regex operator `=~`, `and` / `or` / `not` as words, list literals, `undefined` / `missing` / `nil` / `none`,
  union `|` and intersection `&` of whole paths, paths without the leading `$`, whitespace around the path.
- **Non-standard functions**: `keys()`, `typeof()` / `type()`, `isinstance()` / `is()`, `startswith()`. There is no
  way yet to register a function of your own.
- **The other parts of python-jsonpath**: JSON Pointer and JSON Patch (`pointer()` here only writes a pointer), the
  fluent `query()` API, the async API, the command line, streaming results lazily (results come as a list).
- **Regex patterns** run in the VM's PCRE2 in UTF-8 mode; a string that is not valid UTF-8 (a lone surrogate
  written with `\uD800` in the JSON) never matches.
- Paths are not cached between calls of `jsonpath.find_all(doc, path)`: use `jsonpath.of(path)` to read a path once.

## License

Apache 2.0, see LICENSE. A port of python-jsonpath, Copyright (c) 2023-present James Prior, MIT license. The tests
carry the JSONPath Compliance Test Suite, Copyright 2020 VMware, Inc., BSD-2 license (in tests/data). Both notices
are in NOTICE.
