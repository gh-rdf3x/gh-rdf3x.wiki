### Loading data

For example, you have the `data.nt`, this is the ntriples file with the data. Then, to load the ntriples file you must execute `rdf3xload` command (This is in `bin` directory within `gh-rdf3x` directory).

`$ rdf3xload dataDB data.nt`

where `dataDB` is the name what you want for your database.

This command will create the file `dataDB`, the database loaded in `gh-rdf3x`.

### Querying data

Now, if you have run any SPARQL query in your database e.g. `query.sparql`, you must to use the `rdf3xquery` command (This is in `bin` directory within `gh-rdf3x` directory).

`$ rdf3xquery dataDB query.sparql`

or you can write the query within prompt:

`$ rdf3xquery dataDB`<br>
`>`

Recommend install `rlwrap` utility in this case. And use like this:

`$ rlwrap rdf3xquery dataDB`<br>
`>`

