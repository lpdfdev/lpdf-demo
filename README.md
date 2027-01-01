# Lpdf demos

One small program per Lpdf SDK that renders an XML document, or a document built in code, to a PDF file.

| Language | Package | Demo |
|---|---|---|
| JavaScript | [@lpdfdev/lpdf](https://www.npmjs.com/package/@lpdfdev/lpdf) | [node/](node/) |
| Python | [lpdfdev-lpdf](https://pypi.org/project/lpdfdev-lpdf/) | [python/](python/) |
| Java | [dev.lpdf:lpdf](https://central.sonatype.com/artifact/dev.lpdf/lpdf) | [java/](java/) |
| C# | [Lpdf](https://www.nuget.org/packages/Lpdf) | [dotnet/](dotnet/) |
| PHP | [lpdfdev/lpdf](https://packagist.org/packages/lpdfdev/lpdf) | [php/](php/) |

Each demo's README shows how to run it on your machine or in Docker.

## Examples

[`examples/`](examples/) holds three XML documents and the PDFs they render to. Every demo renders them, and writes the document it builds in code to `examples/output.pdf` when run without arguments.

Each demo is pinned to the SDK version it was written for, in its `package.json`, `requirements.txt`, `pom.xml`, `.csproj` or `composer.json`.

## Docker

The images copy `examples/`, so build them from the repo root:

```bash
docker build -f node/Dockerfile -t lpdf-node-demo .
docker run --rm -v "./examples:/examples" lpdf-node-demo /examples/example1.xml /examples/example1.pdf
```

## Docs

- [lpdf.dev/docs](https://lpdf.dev/docs/)
- [XML schema](https://lpdf.dev/schema/lpdf.xsd)
