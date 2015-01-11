# `LdaModel`
## `inference`
- Mention in docstring that `phi` is computed implicitly be simply plugging in one update eqn into the other
- `Elogthetad` appears unused in `LdaModel.inference`, I think it is left over from the old way of collecting suffstats, from Blei's code.
- What are `sstats`?

## `update_alpha`
- Definitely add comments / organize
- First instance of `dalpha` is unused
 