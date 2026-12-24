# Resolve shortcuts to their targets

Retrieves the metadata for the Drive file that a shortcut refers to,
i.e. the shortcut's target. The returned
[`dribble`](https://googledrive.tidyverse.org/dev/reference/dribble.md)
has the usual columns (`name`, `id`, `drive_resource`), which refer to
the target. It will also include the columns `name_shortcut` and
`id_shortcut`, which refer to the original shortcut. There are 3
possible scenarios:

1.  `file` is a shortcut and user can
    [`drive_get()`](https://googledrive.tidyverse.org/dev/reference/drive_get.md)
    the target. All is simple and well.

2.  `file` is a shortcut, but
    [`drive_get()`](https://googledrive.tidyverse.org/dev/reference/drive_get.md)
    fails for the target. This can happen if the user can see the
    shortcut, but does not have read access to the target. It can also
    happen if the target has been trashed or deleted. In such cases, all
    of the target's metadata, except for `id`, will be missing. Call
    [`drive_get()`](https://googledrive.tidyverse.org/dev/reference/drive_get.md)
    on a problematic `id` to see the specific error.

3.  `file` is not a shortcut. `name_shortcut` and `id_shortcut` will
    both be `NA`.

## Usage

``` r
shortcut_resolve(file)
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
a tibble with one row per file. Extra columns `name_shortcut` and
`id_shortcut` refer to the original shortcut.

## Examples

``` r
# Create a file to make a shortcut to
file <- drive_example_remote("chicken_sheet") |>
  drive_cp(name = "chicken-sheet-for-shortcut")
#> Original file:
#> • chicken_sheet <id: 1SeFXkr3XdzPSuWauzPdN-XnaryOYmZ7sFiUF5t-wSVU>
#> Copied to file:
#> • chicken-sheet-for-shortcut
#>   <id: 11KJ1eizLtNA-e4LVXOWRKJkHUdQ40M04VTOhHYFevfI>

# Create a shortcut
sc1 <- file |>
  shortcut_create(name = "shortcut-1")
#> Created Drive file:
#> • shortcut-1 <id: 1l7z6Myd-aiQ5lXuPyOjgdt7tl_4hBPUs>
#> With MIME type:
#> • application/vnd.google-apps.shortcut

# Create a second shortcut by copying the first
sc1 <- sc1 |>
  drive_cp(name = "shortcut-2")
#> Original file:
#> • shortcut-1 <id: 1l7z6Myd-aiQ5lXuPyOjgdt7tl_4hBPUs>
#> Copied to file:
#> • shortcut-2 <id: 1zWsx5syTd9IWEK_bBRaom58Qobv1DtFa>

# Get the shortcuts
(sc_dat <- drive_find("-[12]$", type = "shortcut"))
#> # A dribble: 2 × 3
#>   name       id                                drive_resource   
#>   <chr>      <drv_id>                          <list>           
#> 1 shortcut-2 1zWsx5syTd9IWEK_bBRaom58Qobv1DtFa <named list [35]>
#> 2 shortcut-1 1l7z6Myd-aiQ5lXuPyOjgdt7tl_4hBPUs <named list [35]>

# Resolve them
(resolved <- shortcut_resolve(sc_dat))
#> ℹ Resolved 2 shortcuts found in 2 files:
#> • shortcut-2 <id: 1zWsx5syTd9IWEK_bBRaom58Qobv1DtFa> ->
#>   chicken-sheet-for-shortcut
#>   <id: 11KJ1eizLtNA-e4LVXOWRKJkHUdQ40M04VTOhHYFevfI>
#> • shortcut-1 <id: 1l7z6Myd-aiQ5lXuPyOjgdt7tl_4hBPUs> ->
#>   chicken-sheet-for-shortcut
#>   <id: 11KJ1eizLtNA-e4LVXOWRKJkHUdQ40M04VTOhHYFevfI>
#> # A dribble: 2 × 5
#>   name                id       name_shortcut id_shortcut drive_resource
#>   <chr>               <drv_id> <chr>         <drv_id>    <list>        
#> 1 chicken-sheet-for-… 11KJ1ei… shortcut-2    1zWsx5s…    <named list>  
#> 2 chicken-sheet-for-… 11KJ1ei… shortcut-1    1l7z6My…    <named list>  

resolved$id
#> <drive_id[2]>
#> [1] 11KJ1eizLtNA-e4LVXOWRKJkHUdQ40M04VTOhHYFevfI
#> [2] 11KJ1eizLtNA-e4LVXOWRKJkHUdQ40M04VTOhHYFevfI
file$id
#> <drive_id[1]>
#> [1] 11KJ1eizLtNA-e4LVXOWRKJkHUdQ40M04VTOhHYFevfI

# Delete the target file
drive_rm(file)
#> File deleted:
#> • chicken-sheet-for-shortcut
#>   <id: 11KJ1eizLtNA-e4LVXOWRKJkHUdQ40M04VTOhHYFevfI>

# (Try to) resolve the shortcuts again
shortcut_resolve(sc_dat)
#> ℹ Resolved 0 of 2 shortcuts found in 2 files:
#> • shortcut-2 <id: 1zWsx5syTd9IWEK_bBRaom58Qobv1DtFa> -> NA
#>   <id: 11KJ1eizLtNA-e4LVXOWRKJkHUdQ40M04VTOhHYFevfI>
#> • shortcut-1 <id: 1l7z6Myd-aiQ5lXuPyOjgdt7tl_4hBPUs> -> NA
#>   <id: 11KJ1eizLtNA-e4LVXOWRKJkHUdQ40M04VTOhHYFevfI>
#> # A dribble: 2 × 5
#>   name  id       name_shortcut id_shortcut drive_resource  
#>   <chr> <drv_id> <chr>         <drv_id>    <list>          
#> 1 NA    11KJ1ei… shortcut-2    1zWsx5s…    <named list [3]>
#> 2 NA    11KJ1ei… shortcut-1    1l7z6My…    <named list [3]>
# No error, but resolution is unsuccessful due to non-existent target

# Clean up
drive_rm(sc_dat)
#> Files deleted:
#> • shortcut-2 <id: 1zWsx5syTd9IWEK_bBRaom58Qobv1DtFa>
#> • shortcut-1 <id: 1l7z6Myd-aiQ5lXuPyOjgdt7tl_4hBPUs>
```
