
[Source](https://www.doctrine-project.org/projects/doctrine-orm/en/current/reference/faq.html#is-it-better-to-write-dql-or-to-generate-it-with-the-query-builder)

 
The purpose of the QueryBuilder is to generate DQL dynamically, which is useful when you have optional filters, conditional joins, etc.

But the QueryBuilder is not an alternative to DQL, it actually generates DQL queries at runtime, which are then interpreted by Doctrine. This means that using the QueryBuilder to build and run a query is actually always slower than only running the corresponding DQL query.

So if you only need to generate a query and bind parameters to it, you should use plain DQL, as this is a simpler and much more readable solution. You should only use the QueryBuilder when you can't achieve what you want to do with a DQL query.
