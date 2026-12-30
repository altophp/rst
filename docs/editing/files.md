# Files

Open a local guide with `RstFile` to edit and save it. This example uses a
temporary copy so you can run it as written.

```php
use Alto\Rst\File\RstFile;
use Alto\Rst\Profile\Profile;

$path = tempnam(sys_get_temp_dir(), 'guide');
try {
    file_put_contents($path, "Guide\n=====\n");
    $file = RstFile::open($path, Profile::symfony());
    $file->editor()->insertTopLevel("Installation\n============\n");
    $file->save();

    echo file_get_contents($path);
} finally {
    unlink($path);
}
```

The saved file contains both headings.

```text
Guide
=====

Installation
============
```

## Save changes

`save()` compares the current file with the opening fingerprint, writes through
a temporary file in the target directory, preserves permission bits, replaces
the target atomically, and reparses the saved bytes.

Use `saveAs()` for a new path. By default, ALTO writes to regular files,
preserves existing unopened targets and leaves symbolic links alone.
[Security](../security.md) covers path permissions and backups.

## Handle concurrent edits

If another editor saves the file first, `save()` raises `FileConflictException`.
Keep the pending diff, reopen the file and reapply your changes to the latest
source. Review the new diff before saving.

`FileReadException` and `FileWriteException` identify read and write errors.
Catch `Alto\Rst\Exception\RstExceptionInterface` to handle all ALTO RST
exceptions together. `SaveOptions` controls comparison and atomic replacement.
