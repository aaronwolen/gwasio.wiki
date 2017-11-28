As of version 1.10.4-3 `data.table::fread()` [doesn't support reading from compressed files][1], although it has been [added to the roadmap][2]. The recommended workaround is to pass a shell command to `fread()` that decompresses the file. For example:

```r
fread("gzcat data.csv.gz")
```

However, this approach is isn't ideal for programming because `gwasio` will have to figure out which programs are available on each platform and assemble the appropriate commands on the fly.

To workaround this limitation `gwasio` will first decompress `.zip`/`.gz` files to a temporary directory and then read the data from there. I performed some benchmarking to see how this approach compares with the shell command approach and found they are pretty close.

## zip files

**Code**

```
coga.file <- "~/Desktop/ALABSX_full.assoc.dosage.csv.gz"

approach1 <- function(x = coga.file) {
  out.file <- tools::file_path_sans_ext(x)
  R.utils::gunzip(x, destname = out.file, overwrite = TRUE, remove = FALSE)
  data.table::fread(out.file, showProgress = FALSE)
}

approach2 <- function(x = coga.file) {
  data.table::fread(paste("gzcat", x), showProgress = FALSE)
}

microbenchmark::microbenchmark(approach1(), approach2(), times = 5)
```

**Results**

```
Unit: seconds
        expr      min       lq     mean   median       uq      max neval
 approach1() 18.22412 18.63859 21.35836 21.66302 23.42030 24.84578     5
 approach2() 15.16789 16.45025 17.68568 16.61914 18.68305 21.50808     5
```

## gzip files

**Code**

```r
coga.file <- "~/Desktop/ALABSX_full.assoc.dosage.csv.zip"

approach1 <- function(x = coga.file) {
  out.file <- tools::file_path_sans_ext(x)
  utils::unzip(x, exdir = dirname(out.file), overwrite = TRUE)
  data.table::fread(out.file, showProgress = FALSE)
}

approach2 <- function(x = coga.file) {
  data.table::fread(paste("unzip -cq", x), showProgress = FALSE)
}

microbenchmark::microbenchmark(approach1(), approach2(), times = 5)
```

**Results**

```
Unit: seconds
        expr      min       lq     mean   median       uq      max neval
 approach1() 16.94003 18.49723 18.93928 18.74312 19.38811 21.12792     5
 approach2() 20.71824 22.42400 23.59795 23.37778 25.03764 26.43211     5
```

## readr

Here are the results from `readr` for comparison:

### zip

```r
microbenchmark::microbenchmark(readr::read_csv("~/Desktop/ALABSX_full.assoc.dosage.csv.zip", progress = FALSE), times = 3)
```

```
      min       lq     mean   median       uq      max neval
 28.02884 28.42702 35.82394 28.82519 39.72148 50.61778     3
```

### gzip

```r
microbenchmark::microbenchmark(readr::read_csv("~/Desktop/ALABSX_full.assoc.dosage.csv.gz", progress = FALSE), times = 3)
```

```
      min       lq     mean   median       uq      max neval
 29.80375 30.12312 30.40082 30.44248 30.69935 30.95622     3
```

[1]: https://github.com/Rdatatable/data.table/issues/717
[2]: https://github.com/Rdatatable/data.table/issues/2247