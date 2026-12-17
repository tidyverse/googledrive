# Create a new blank Drive file

Creates a new blank Drive file. Note there are better options for these
special cases:

- Creating a folder? Use
  [`drive_mkdir()`](https://googledrive.tidyverse.org/dev/reference/drive_mkdir.md).

- Want to upload existing local content into a new Drive file? Use
  [`drive_upload()`](https://googledrive.tidyverse.org/dev/reference/drive_upload.md).

## Usage

``` r
drive_create(name, path = NULL, type = NULL, ..., overwrite = NA)
```

## Arguments

- name:

  Name for the new file or, optionally, a path that specifies an
  existing parent folder, as well as the new file name.

- path:

  Target destination for the new item, i.e. a folder or a shared drive.
  Can be given as an actual path (character), a file id or URL marked
  with
  [`as_id()`](https://googledrive.tidyverse.org/dev/reference/drive_id.md),
  or a
  [`dribble`](https://googledrive.tidyverse.org/dev/reference/dribble.md).
  Defaults to your "My Drive" root folder. If `path` is a shortcut to a
  folder, it is automatically resolved to its target folder.

- type:

  Character. Create a blank Google Doc, Sheet or Slides by setting
  `type` to `document`, `spreadsheet`, or `presentation`, respectively.
  All non-`NULL` values for `type` are pre-processed with
  [`drive_mime_type()`](https://googledrive.tidyverse.org/dev/reference/drive_mime_type.md).

- ...:

  Named parameters to pass along to the Drive API. Has [dynamic
  dots](https://rlang.r-lib.org/reference/dyn-dots.html) semantics. You
  can affect the metadata of the target file by specifying properties of
  the Files resource via `...`. Read the "Request body" section of the
  Drive API docs for the associated endpoint to learn about relevant
  parameters.

- overwrite:

  Logical, indicating whether to check for a pre-existing file at the
  targeted "filepath". The quotes around "filepath" refer to the fact
  that Drive does not impose a 1-to-1 relationship between filepaths and
  files, like a typical file system; read more about that in
  [`drive_get()`](https://googledrive.tidyverse.org/dev/reference/drive_get.md).

  - `NA` (default): Just do the operation, even if it results in
    multiple files with the same filepath.

  - `TRUE`: Check for a pre-existing file at the filepath. If there is
    zero or one, move a pre-existing file to the trash, then carry on.
    Note that the new file does not inherit any properties from the old
    one, such as sharing or publishing settings. It will have a new file
    ID. An error is thrown if two or more pre-existing files are found.
    If you need to keep the file ID (and its sharing/publishing
    settings), use
    [`drive_update()`](https://googledrive.tidyverse.org/dev/reference/drive_update.md)
    or
    [`drive_put()`](https://googledrive.tidyverse.org/dev/reference/drive_put.md).

  - `FALSE`: Error if there is any pre-existing file at the filepath.

  Note that existence checks, based on filepath, are expensive
  operations, i.e. they require additional API calls.

## Value

An object of class
[`dribble`](https://googledrive.tidyverse.org/dev/reference/dribble.md),
a tibble with one row per file.

## See also

Wraps the `files.create` endpoint:

- <https://developers.google.com/drive/api/v3/reference/files/create>

## Examples

``` r
# Create a blank Google Doc named 'WordStar' in
# your 'My Drive' root folder and star it
wordstar <- drive_create("WordStar", type = "document", starred = TRUE)
#> Created Drive file:
#> • WordStar <id: 1RuS-Sf8PRVBoYDEiqNfj_F2ZKr-QmeAFKfmRdsmzLrE>
#> With MIME type:
#> • application/vnd.google-apps.document

# is 'WordStar' really starred? YES
purrr::pluck(wordstar, "drive_resource", 1, "starred")
#> [1] TRUE

# Create a blank Google Slides presentation in
# the root folder, and set its description
execuvision <- drive_create(
  "ExecuVision",
  type = "presentation",
  description = "deeply nested bullet lists FTW"
)
#> Created Drive file:
#> • ExecuVision <id: 19wjkD8sppNgnu2j0uppBvIsR7KK0k-JzisBK6UL8AJs>
#> With MIME type:
#> • application/vnd.google-apps.presentation

# Did we really set the description? YES
purrr::pluck(execuvision, "drive_resource", 1, "description")
#> [1] "deeply nested bullet lists FTW"

# check out the new presentation
drive_browse(execuvision)

# Create folder 'b4xl' in the root folder,
# then create an empty new Google Sheet in it
b4xl <- drive_mkdir("b4xl")
#> Created Drive file:
#> • b4xl <id: 1rIzO0Rcmg2NCjDy4URc8zNz5SUgDOTlV>
#> With MIME type:
#> • application/vnd.google-apps.folder
drive_create("VisiCalc", path = b4xl, type = "spreadsheet")
#> Created Drive file:
#> • VisiCalc <id: 11L6aRK3AfO4-Dr0jdpks9XU_XZysCGh0zm39Nm_dAUQ>
#> With MIME type:
#> • application/vnd.google-apps.spreadsheet

# Another way to create a Google Sheet in the folder 'b4xl'
drive_create("b4xl/SuperCalc", type = "spreadsheet")
#> Created Drive file:
#> • SuperCalc <id: 1Z8JAlVHvwbU2AJUCzJmhYuGIjZlUPoTNmP34n54iVqM>
#> With MIME type:
#> • application/vnd.google-apps.spreadsheet

# Yet another way to create a new file in a folder,
# this time specifying parent `path` as a character
drive_create("Lotus 1-2-3", path = "b4xl", type = "spreadsheet")
#> Created Drive file:
#> • Lotus 1-2-3 <id: 17TNNu23XSPvkF1kul4XosOaNchE_O47KW655moyyLfI>
#> With MIME type:
#> • application/vnd.google-apps.spreadsheet

# Did we really create those Sheets in the intended folder? YES
drive_ls("b4xl")
#> # A dribble: 3 × 3
#>   name        id       drive_resource   
#>   <chr>       <drv_id> <list>           
#> 1 Lotus 1-2-3 17TNNu2… <named list [38]>
#> 2 SuperCalc   1Z8JAlV… <named list [39]>
#> 3 VisiCalc    11L6aRK… <named list [39]>

# `overwrite = FALSE` errors if file already exists at target filepath
# THIS WILL ERROR!
drive_create("VisiCalc", path = b4xl, overwrite = FALSE)
#> Error in check_for_overwrite(params[["parents"]], params[["name"]], overwrite): 1 item already exists at the target filepath and `overwrite =
#> FALSE`:
#> • VisiCalc <id: 11L6aRK3AfO4-Dr0jdpks9XU_XZysCGh0zm39Nm_dAUQ>

# `overwrite = TRUE` moves an existing file to trash, then proceeds
drive_create("VisiCalc", path = b4xl, overwrite = TRUE)
#> File trashed:
#> • VisiCalc <id: 11L6aRK3AfO4-Dr0jdpks9XU_XZysCGh0zm39Nm_dAUQ>
#> Created Drive file:
#> • VisiCalc <id: 1g2fUzO88pzpMJCoJ4bQmMgVd13eRgYQr>
#> With MIME type:
#> • application/octet-stream

# Clean up
drive_rm(wordstar, b4xl, execuvision)
#> Files deleted:
#> • WordStar <id: 1RuS-Sf8PRVBoYDEiqNfj_F2ZKr-QmeAFKfmRdsmzLrE>
#> • b4xl <id: 1rIzO0Rcmg2NCjDy4URc8zNz5SUgDOTlV>
#> • ExecuVision <id: 19wjkD8sppNgnu2j0uppBvIsR7KK0k-JzisBK6UL8AJs>
```
