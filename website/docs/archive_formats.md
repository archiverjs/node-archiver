---
id: "archive-formats"
title: "Archive Formats"
sidebar_label: "Archive Formats"
---

## Built-in Formats

Archiver supports the following formats out of the box.

### ZIP

The [zip-stream](https://www.npmjs.com/package/zip-stream) package is used to produce ZIP archives.

### TAR

The [tar-stream](https://www.npmjs.com/package/tar-stream) package is used to produce TAR archives.

Use `new TarArchive({ gzip: true })` for a compressed tar archive.

### JSON

The JSON format is designed primarily for debugging and just collects and stringifies the entry data into JSON.

See the [Archiver API](/docs/archiver/) for the constructors and their options.
