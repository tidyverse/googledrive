# Move Drive files to or from trash

Move Drive files to or from trash

## Usage

``` r
drive_trash(file)

drive_untrash(file)
```

## Arguments

- file:

  Something that identifies the file(s) of interest on your Google
  Drive. Can be a character vector of names/paths, a character vector of
  file ids or URLs marked with
  [`as_id()`](https://googledrive.tidyverse.org/dev/reference/drive_id.md),
  or a
  [`dribble`](https://googledrive.tidyverse.org/dev/reference/dribble.md).

## Value

An object of class
[`dribble`](https://googledrive.tidyverse.org/dev/reference/dribble.md),
a tibble with one row per file.

## Examples

``` r
# Create a file and put it in the trash.
file <- drive_example_remote("chicken.txt") |>
  drive_cp("chicken-trash.txt")
#> Original file:
#> • chicken.txt <id: 1wOLeWVRkTb6lDmLRiOhg9iKM7DlN762Y>
#> Copied to file:
#> • chicken-trash.txt <id: 1QCGuEqFsOpZgB22JUKHnGP0J3Qlbj1TR>
drive_trash("chicken-trash.txt")
#> File trashed:
#> • chicken-trash.txt <id: 1QCGuEqFsOpZgB22JUKHnGP0J3Qlbj1TR>

# Confirm it's in the trash
drive_find(trashed = TRUE)
#> # A dribble: 87 × 3
#>    name                 id       drive_resource   
#>    <chr>                <drv_id> <list>           
#>  1 chicken-trash.txt    1QCGuEq… <named list [44]>
#>  2 name-squatter-rename 1XE5K-f… <named list [42]>
#>  3 name-squatter-mv     1nC17x_… <named list [42]>
#>  4 name-squatter-upload 19Rd0hU… <named list [42]>
#>  5 name-squatter-rename 1FUYejG… <named list [42]>
#>  6 name-squatter-mv     1wGi6ha… <named list [42]>
#>  7 name-squatter-upload 1B0VUM1… <named list [42]>
#>  8 name-squatter-rename 128pghW… <named list [42]>
#>  9 name-squatter-mv     1ITEaL0… <named list [42]>
#> 10 name-squatter-upload 1_Tb1Fb… <named list [42]>
#> # ℹ 77 more rows

# Remove it from the trash and confirm
drive_untrash("chicken-trash.txt")
#> File untrashed:
#> • chicken-trash.txt <id: 1QCGuEqFsOpZgB22JUKHnGP0J3Qlbj1TR>
drive_find(trashed = TRUE)
#> # A dribble: 86 × 3
#>    name                 id       drive_resource   
#>    <chr>                <drv_id> <list>           
#>  1 name-squatter-rename 1XE5K-f… <named list [42]>
#>  2 name-squatter-mv     1nC17x_… <named list [42]>
#>  3 name-squatter-upload 19Rd0hU… <named list [42]>
#>  4 name-squatter-rename 1FUYejG… <named list [42]>
#>  5 name-squatter-mv     1wGi6ha… <named list [42]>
#>  6 name-squatter-upload 1B0VUM1… <named list [42]>
#>  7 name-squatter-rename 128pghW… <named list [42]>
#>  8 name-squatter-mv     1ITEaL0… <named list [42]>
#>  9 name-squatter-upload 1_Tb1Fb… <named list [42]>
#> 10 name-squatter-rename 1I4ubG2… <named list [42]>
#> # ℹ 76 more rows

# Clean up
drive_rm("chicken-trash.txt")
#> File deleted:
#> • chicken-trash.txt <id: 1QCGuEqFsOpZgB22JUKHnGP0J3Qlbj1TR>
```
