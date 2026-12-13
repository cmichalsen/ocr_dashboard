# Rules for the coder

Short rules learned from review. Each one has an example. A new rule is added after a PR merges,
when a mistake could happen again.

## Writing (from PR 1)

- Wrap prose lines at about 100 characters, so diffs are easy to read.
  Example: break a long bullet after a comma instead of letting it run to 200 characters.
- Explain each term in brackets the first time a file uses it.
  Example: "Dockge (a web tool that runs Docker stacks on the NAS)".
- Say "will" for things that later PRs add, so nobody looks for a file that isn't there yet.
  Example: "This repo will hold a dashboard", not "This repo holds a dashboard".
- When a label's word list is not decided yet, say which PR decides it.
  Example: "`block` (which stage of the pipeline; word list fixed in PR 5)".
- The label safety rule always names all four things that never go in a label.
  Example: "never file names, paths, document ids or document text".
