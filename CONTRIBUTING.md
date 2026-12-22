# Contribute

Overall guidance on contributing to a PyAnsys library appears in the
[Contributing] topic in the *PyAnsys developer's guide*. Ensure that you
are thoroughly familiar with this guide before attempting to contribute to
PyAnsys MCP.

[Contributing]: https://dev.docs.pyansys.com/how-to/contributing.html

<!-- Begin content specific to your library here. -->

## Building the PDF documentation

Install the project's documentation dependencies, Mermaid CLI, and a LaTeX
distribution with `latexmk` and the `fontawesome5` package. Mermaid CLI also
requires a headless Chrome installation.

```sh
npm install --global @mermaid-js/mermaid-cli@11.4.2
make -C doc pdf
```
