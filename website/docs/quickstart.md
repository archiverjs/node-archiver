---
id: quickstart
title: Quickstart
---

## Installation

Archiver is available on [npm](https://www.npmjs.com/package/archiver).

`$ npm install archiver`

## Examples

### Write a ZIP file

Run this example as an ES module from a directory containing `file1.txt` and a folder named `subdir`.

```js
import fs from "node:fs";
import { ZipArchive } from "archiver";

// create a file to stream archive data to.
const output = fs.createWriteStream("example.zip");
const archive = new ZipArchive({
  zlib: { level: 9 }, // Sets the compression level.
});

// listen for all archive data to be written
// 'close' event is fired only when a file descriptor is involved
output.on("close", function () {
  console.log(archive.pointer() + " total bytes");
  console.log(
    "archiver has been finalized and the output file descriptor has closed.",
  );
});

// good practice to catch warnings (ie stat failures and other non-blocking errors)
archive.on("warning", function (err) {
  if (err.code === "ENOENT") {
    // log warning
  } else {
    // throw error
    throw err;
  }
});

// good practice to catch this error explicitly
archive.on("error", function (err) {
  throw err;
});

// pipe archive data to the file
output.on("error", (err) => {
  throw err;
});
archive.pipe(output);

// append a file from stream
const file1 = "file1.txt";
archive.append(fs.createReadStream(file1), { name: "file1.txt" });

// append a file from string
archive.append("string cheese!", { name: "file2.txt" });

// append a file from buffer
const buffer3 = Buffer.from("buff it!");
archive.append(buffer3, { name: "file3.txt" });

// append a file
archive.file("file1.txt", { name: "file4.txt" });

// append files from a sub-directory and naming it `new-subdir` within the archive
archive.directory("subdir/", "new-subdir");

// append files from a sub-directory, putting its contents at the root of archive
archive.directory("subdir/", false);

// append files from a glob pattern
archive.glob("file*.txt", {}, { prefix: "from-glob" });

// finalize the archive (ie we are done appending files but streams have to finish yet)
// 'close', 'end' or 'finish' may be fired right after calling this method so register to them beforehand
archive.finalize();
```

### Create a gzip-compressed TAR in memory

For small archives, use Node's `buffer` stream consumer to collect the output in a single `Buffer`. Start reading before finalizing and wait for both promises.

```js
import { buffer } from "node:stream/consumers";
import { TarArchive } from "archiver";

const archive = new TarArchive({ gzip: true });
archive.append("foo", { name: "file-a.txt" });
archive.append("bar", { name: "file-b.txt" });

const [tgz] = await Promise.all([buffer(archive), archive.finalize()]);
```

`tgz` contains the complete `.tar.gz` file. For large archives, pipe the output to a writable stream to limit memory use.
