All kinds have a 'text' viewer panel, providing a textual description of the executed object, as well as an 'expression' viewer panel providing the original expression that was executed, and, if applicable, a graphical viewer such as tables or a graph.  Additional panels are described below:

- Typeside
-- DP: When given an equation whose syntax matches that of the equations section of the typeside literal, returns yes, no, or times out depending on if that equation is provable. 
-- Model: When given a type t1,...,tN -> t, displays all the terms of that type.  This will hang the viewer if there are infinitely many such terms; it is designed to show these terms when we already know there are finitely many of them. 

- Schema
-- Graph: Shows the underlying graph of the schema (no equations, etc).
-- DP: When given an equation whose syntax matches that of the observation equations, returns yes, no, or times out depending on if that equation is provable.  A path equation such as X.p.q = X.l should be input as forall x:X. p(q(x)) = l(x).
-- Acyclic: Returns yes or no if the underlying graph of the schema is acyclic.

- Instance
-- Tables: Shows the instance in a tabular form.  Note that the tables associated with an instance are only unique up to unique isomorphism of the generators.
-- TyAlg: Shows the type algebra of the instance.  This is an instance on the empty schema that captures the type-valued equalities between the instance's labelled nulls.
-- Sat: When given a type (not entity), displays all the (closed) terms of that type.  This will hang the viewer if there are infinitely many such terms; it is designed to show these terms when we already know there are finitely many of them.  It is primarily used when there are non-trivial type algebras.
-- DP: When given an equation of the form found in each instance's equations section, returns yes or no.

- Mapping
-- Graph: Displays the entity part of a schema mapping as a graph.
-- Collage: the collage of a mapping F : C -> D is the schema C + D + some equations induced by F.  This tab shows this mapping as text.

- Query
-- Unnest: This shows the given query un-nested to eliminate expressions with more than one "." in them to have only one "." in them, by introducing new FOR-bound variables.  The algorithm employed is incomplete in a handful of cases because it uses a "single-pass approach".
-- SQL:  This shows SQL equivalent to evaluating the query.  Restricted to SQL typesides.

- Transform

- Constraints

- Command

- Graph

