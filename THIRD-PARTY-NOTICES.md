# Third-party software in Statoryo

Statoryo includes the software below, made by others. Each part is used under its own licence,
and the Statoryo licence does not limit the rights those licences give you. Several parts, R among
them, are under the GNU General Public License (GPL) or the GNU Lesser General Public License (LGPL):
you may get their source code from the places listed here. You can also ask for a copy of the source
code of any GPL or LGPL part, as it is in a Statoryo release, through this repository's Issues page;
this offer is valid for three years after that release.

The R program and packages run as a separate program that Statoryo starts; they are not built into
Statoryo's own program.

This list was made from the runtimes of macOS (Apple silicon) in Statoryo 0.3.0-beta.2 and Windows (x64) in Statoryo 0.3.0-beta.1: R 4.3.3, 132 R packages and
Quarto 1.11.10. Each platform has CRAN's own builds of R and the packages for that platform, so a
package's version can differ between platforms; both are listed.

## R

R 4.3.3, GPL-2 | GPL-3, copyright The R Core Team and others.
Source: [R-4.3.3.tar.gz](https://cran.r-project.org/src/base/R-4/R-4.3.3.tar.gz).
R's own list of the code it includes from others is in the installed app, in `runtime/R/doc/COPYRIGHTS`.

## R packages

CRAN keeps the source of every version of a package: the page linked lists the current one, and its
"Old sources" link the earlier ones.

| Package | macOS (Apple silicon) | Windows (x64) | Licence | Source |
|---|---|---|---|---|
| askpass | 1.2.1 | 1.2.1 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=askpass) |
| backports | 1.5.0 | 1.5.1 | GPL-2 or GPL-3 | [CRAN](https://cran.r-project.org/package=backports) |
| base64enc | 0.1-3 | 0.1-6 | GPL-2 or GPL-3 | [CRAN](https://cran.r-project.org/package=base64enc) |
| BayesFactor | 0.9.12-4.7 | 0.9.12-4.7 | GPL-2 | [CRAN](https://cran.r-project.org/package=BayesFactor) |
| bit | 4.6.0 | 4.6.0 | GPL-2 or GPL-3 | [CRAN](https://cran.r-project.org/package=bit) |
| bit64 | 4.6.0-1 | 4.8.6 | GPL-2 or GPL-3 | [CRAN](https://cran.r-project.org/package=bit64) |
| boot | 1.3-29 | 1.3-29 | Unlimited | [CRAN](https://cran.r-project.org/package=boot) |
| broom | 1.0.8 | 1.0.13 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=broom) |
| bslib | 0.9.0 | 0.12.0 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=bslib) |
| cachem | 1.1.0 | 1.1.0 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=cachem) |
| carrier | not included | 0.4.0 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=carrier) |
| cellranger | 1.1.0 | 1.1.0 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=cellranger) |
| cli | 3.6.5 | 3.6.6 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=cli) |
| clipr | 0.8.0 | 0.8.1 | GPL-3 | [CRAN](https://cran.r-project.org/package=clipr) |
| coda | 0.19-4.1 | 0.19-4.1 | GPL (>= 2) | [CRAN](https://cran.r-project.org/package=coda) |
| contfrac | 1.1-12 | 1.1-13 | GPL-2 | [CRAN](https://cran.r-project.org/package=contfrac) |
| cpp11 | 0.5.2 | 0.5.5 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=cpp11) |
| crayon | 1.5.3 | 1.5.3 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=crayon) |
| curl | 6.4.0 | 8.3.0 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=curl) |
| deSolve | 1.40 | 1.42 | GPL (>= 2) | [CRAN](https://cran.r-project.org/package=deSolve) |
| DiagrammeR | 1.0.11 | 1.0.12 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=DiagrammeR) |
| DiagrammeRsvg | 0.1 | 0.1 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=DiagrammeRsvg) |
| digest | 0.6.37 | 0.6.39 | GPL (>= 2) | [CRAN](https://cran.r-project.org/package=digest) |
| dplyr | 1.1.4 | 1.2.1 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=dplyr) |
| elliptic | 1.4-0 | 1.5-1 | GPL-2 | [CRAN](https://cran.r-project.org/package=elliptic) |
| evaluate | 1.0.4 | 1.0.5 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=evaluate) |
| farver | 2.1.2 | 2.1.2 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=farver) |
| fastmap | 1.2.0 | 1.2.0 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=fastmap) |
| fontawesome | 0.5.3 | 0.5.3 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=fontawesome) |
| forcats | 1.0.0 | 1.0.1 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=forcats) |
| fs | 1.6.6 | 2.1.0 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=fs) |
| generics | 0.1.4 | 0.1.4 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=generics) |
| ggplot2 | 3.5.2 | 4.0.5 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=ggplot2) |
| glue | 1.8.0 | 1.8.1 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=glue) |
| GPArotation | 2026.8-2 | 2026.8-2 | GPL (>= 2) | [CRAN](https://cran.r-project.org/package=GPArotation) |
| gtable | 0.3.6 | 0.3.6 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=gtable) |
| haven | 2.6.1 | 2.6.1 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=haven) |
| highr | 0.11 | 0.12 | GPL | [CRAN](https://cran.r-project.org/package=highr) |
| hms | 1.1.3 | 1.1.4 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=hms) |
| htmltools | 0.5.8.1 | 0.5.9 | GPL (>= 2) | [CRAN](https://cran.r-project.org/package=htmltools) |
| htmlwidgets | 1.6.4 | 1.6.4 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=htmlwidgets) |
| hypergeo | 1.2-14 | 1.2-15 | GPL-2 | [CRAN](https://cran.r-project.org/package=hypergeo) |
| igraph | 2.1.4 | 2.3.4 | GPL (>= 2) | [CRAN](https://cran.r-project.org/package=igraph) |
| isoband | 0.2.7 | 0.3.0 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=isoband) |
| jquerylib | 0.1.4 | 0.1.4 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=jquerylib) |
| jsonlite | 2.0.0 | 2.1.0 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=jsonlite) |
| knitr | 1.50 | 1.53 | GPL | [CRAN](https://cran.r-project.org/package=knitr) |
| labeling | 0.4.3 | 0.4.3 | MIT + file LICENSE or Unlimited | [CRAN](https://cran.r-project.org/package=labeling) |
| lattice | 0.22-5 | 0.22-5 | GPL (>= 2) | [CRAN](https://cran.r-project.org/package=lattice) |
| lavaan | 0.6-17 | 0.6-17 | GPL (>= 2) | [CRAN](https://cran.r-project.org/package=lavaan) |
| lifecycle | 1.0.4 | 1.0.5 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=lifecycle) |
| lme4 | 1.1-35.5 | 1.1-35.5 | GPL (>= 2) | [CRAN](https://cran.r-project.org/package=lme4) |
| lmerTest | 3.1-3 | 3.1-3 | GPL (>= 2) | [CRAN](https://cran.r-project.org/package=lmerTest) |
| lobstr | not included | 1.2.2 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=lobstr) |
| magrittr | 2.0.3 | 2.0.5 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=magrittr) |
| MASS | 7.3-60.0.1 | 7.3-60.0.1 | GPL-2 or GPL-3 | [CRAN](https://cran.r-project.org/package=MASS) |
| Matrix | 1.6-5 | 1.6-5 | GPL (>= 2) or file LICENCE | [CRAN](https://cran.r-project.org/package=Matrix) |
| MatrixModels | 0.5-4 | 0.5-4 | GPL (>= 2) | [CRAN](https://cran.r-project.org/package=MatrixModels) |
| memoise | 2.0.1 | 2.0.1 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=memoise) |
| mgcv | 1.9-1 | not included | GPL (>= 2) | [CRAN](https://cran.r-project.org/package=mgcv) |
| mice | 3.20.0 | 3.20.0 | GPL (>= 2) | [CRAN](https://cran.r-project.org/package=mice) |
| mime | 0.13 | 0.13 | GPL | [CRAN](https://cran.r-project.org/package=mime) |
| minqa | 1.2.8 | 1.2.8 | GPL-2 | [CRAN](https://cran.r-project.org/package=minqa) |
| mirai | not included | 2.7.4 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=mirai) |
| mnormt | 2.1.1 | 2.1.2 | GPL-2 or GPL-3 | [CRAN](https://cran.r-project.org/package=mnormt) |
| mvtnorm | 1.3-3 | 1.5-0 | GPL-2 | [CRAN](https://cran.r-project.org/package=mvtnorm) |
| nanonext | not included | 1.10.4 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=nanonext) |
| nanoparquet | 0.4.2 | 0.5.2 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=nanoparquet) |
| nlme | 3.1-164 | 3.1-164 | GPL (>= 2) | [CRAN](https://cran.r-project.org/package=nlme) |
| nloptr | 2.2.1 | 2.2.1 | LGPL (>= 3) | [CRAN](https://cran.r-project.org/package=nloptr) |
| nnet | 7.3-19 | 7.3-19 | GPL-2 or GPL-3 | [CRAN](https://cran.r-project.org/package=nnet) |
| numDeriv | 2016.8-1.1 | 2016.8-1.1 | GPL-2 | [CRAN](https://cran.r-project.org/package=numDeriv) |
| officer | 0.6.10 | 0.7.9 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=officer) |
| openssl | 2.3.3 | 3.0.0 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=openssl) |
| openxlsx | 4.2.8 | 4.2.9 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=openxlsx) |
| ordinal | 2023.12-4 | 2023.12-4 | GPL (>= 2) | [CRAN](https://cran.r-project.org/package=ordinal) |
| pbapply | 1.7-2 | 1.7-5 | GPL (>= 2) | [CRAN](https://cran.r-project.org/package=pbapply) |
| pbivnorm | 0.6.0 | 0.6.0 | GPL (>= 2) | [CRAN](https://cran.r-project.org/package=pbivnorm) |
| pdftools | 3.5.0 | 3.9.1 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=pdftools) |
| pillar | 1.11.0 | 1.11.1 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=pillar) |
| pkgconfig | 2.0.3 | 2.0.3 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=pkgconfig) |
| prettyunits | 1.2.0 | 1.2.0 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=prettyunits) |
| progress | 1.2.3 | 1.2.3 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=progress) |
| psych | 2.6.9 | 2.6.9 | GPL (>= 2) | [CRAN](https://cran.r-project.org/package=psych) |
| purrr | 1.0.4 | 1.3.0 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=purrr) |
| pwr | 1.3-0 | 1.3-0 | GPL (>= 3) | [CRAN](https://cran.r-project.org/package=pwr) |
| qpdf | 1.4.1 | 1.4.1 | Apache License 2.0 | [CRAN](https://cran.r-project.org/package=qpdf) |
| quadprog | 1.5-8 | 1.5-8 | GPL (>= 2) | [CRAN](https://cran.r-project.org/package=quadprog) |
| R6 | 2.6.1 | 2.6.1 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=R6) |
| ragg | 1.4.0 | 1.6.0 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=ragg) |
| rappdirs | 0.3.3 | 0.3.4 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=rappdirs) |
| RColorBrewer | 1.1-3 | 1.1-3 | Apache License 2.0 | [CRAN](https://cran.r-project.org/package=RColorBrewer) |
| Rcpp | 1.1.0 | 1.1.2 | GPL (>= 2) | [CRAN](https://cran.r-project.org/package=Rcpp) |
| RcppArmadillo | not included | 15.8.1-1 | GPL (>= 2) | [CRAN](https://cran.r-project.org/package=RcppArmadillo) |
| RcppEigen | 0.3.4.0.2 | 0.5.0.1-1 | GPL (>= 2) or file LICENSE | [CRAN](https://cran.r-project.org/package=RcppEigen) |
| readr | 2.1.5 | 2.2.0 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=readr) |
| readxl | 1.4.5 | 1.6.0 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=readxl) |
| rematch | 2.0.0 | 2.0.0 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=rematch) |
| rlang | 1.3.0 | 1.3.0 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=rlang) |
| rmarkdown | 2.29 | 2.33 | GPL-3 | [CRAN](https://cran.r-project.org/package=rmarkdown) |
| rpart | 4.1.23 | 4.1.23 | GPL-2 or GPL-3 | [CRAN](https://cran.r-project.org/package=rpart) |
| rstudioapi | 0.17.1 | 0.19.0 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=rstudioapi) |
| S7 | 1.0.1 | 1.0.1 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=S7) |
| sass | 0.4.10 | 0.5.0 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=sass) |
| scales | 1.4.0 | 1.4.0 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=scales) |
| seminr | 2.6.0 | 2.6.0 | GPL-3 | [CRAN](https://cran.r-project.org/package=seminr) |
| semTools | 0.5-7 | 0.5-7 | GPL (>= 2) | [CRAN](https://cran.r-project.org/package=semTools) |
| stringi | 1.8.7 | 1.8.9 | file LICENSE | [CRAN](https://cran.r-project.org/package=stringi) |
| stringr | 1.5.1 | 1.6.0 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=stringr) |
| survival | 3.5-8 | 3.5-8 | LGPL (>= 2) | [CRAN](https://cran.r-project.org/package=survival) |
| sys | 3.4.3 | 3.4.3 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=sys) |
| systemfonts | 1.2.3 | 1.3.6 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=systemfonts) |
| textshaping | 1.0.1 | 1.1.0 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=textshaping) |
| tibble | 3.3.0 | 3.3.1 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=tibble) |
| tidyr | 1.3.1 | 1.3.2 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=tidyr) |
| tidyselect | 1.2.1 | 1.2.1 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=tidyselect) |
| tinytex | 0.57 | 0.62 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=tinytex) |
| tzdb | 0.5.0 | 0.5.0 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=tzdb) |
| ucminf | 1.2.2 | 1.2.3 | GPL (>= 2) | [CRAN](https://cran.r-project.org/package=ucminf) |
| utf8 | 1.2.6 | 1.2.6 | Apache License (== 2.0) or file LICENSE | [CRAN](https://cran.r-project.org/package=utf8) |
| uuid | 1.2-1 | 1.2-2 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=uuid) |
| V8 | 6.0.4 | 8.3.0 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=V8) |
| vctrs | 0.6.5 | 0.7.4 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=vctrs) |
| viridisLite | 0.4.2 | 0.4.3 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=viridisLite) |
| visNetwork | 2.1.2 | 2.1.4 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=visNetwork) |
| vroom | 1.6.5 | 1.7.1 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=vroom) |
| withr | 3.0.2 | 3.0.3 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=withr) |
| writexl | 1.5.4 | 2.0.1 | BSD_2_clause + file LICENSE | [CRAN](https://cran.r-project.org/package=writexl) |
| xfun | 0.52 | 0.64 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=xfun) |
| xml2 | 1.3.8 | 1.6.0 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=xml2) |
| yaml | 2.3.10 | 2.3.12 | BSD_3_clause + file LICENSE | [CRAN](https://cran.r-project.org/package=yaml) |
| zip | 2.3.3 | 3.0.2 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/package=zip) |

## Libraries built into R and the R packages

These libraries are compiled into R or into the R packages named, by CRAN when it builds them. They
were found in the compiled files of each runtime; the version is shown where the files record it.
Windows files keep fewer names than macOS ones, so on Windows a library can be built in without being
found here; Rtools43 (below) lists every library CRAN's Windows builds use.

| Library | macOS (Apple silicon) | Windows (x64) | Licence | Source |
|---|---|---|---|---|
| libcurl | 8.14.1, in curl | 7.88.1, 8.14.1, in R, curl | curl (MIT-style) | [source](https://curl.se/download/) |
| OpenSSL | 3.3.2, in openssl | 3.1.2, 3.1.4, 3.5.10, in R, curl, openssl | Apache-2.0 | [source](https://github.com/openssl/openssl) |
| zlib | 1.2.5, 1.3.0.1, in igraph, V8 | 1.2.13, 1.3.1, in haven, igraph, openssl, qpdf, ragg, systemfonts, Tcl/Tk, textshaping, writexl, xml2 | Zlib | [source](https://zlib.net/) |
| bzip2 | in R, grDevices, pdftools, ragg, systemfonts, textshaping | 1.0.8, in R, grDevices, pdftools, ragg, systemfonts, textshaping | bzip2 (BSD-style) | [source](https://sourceware.org/bzip2/) |
| xz (liblzma) | in R, grDevices, ragg | in grDevices, ragg | 0BSD | [source](https://tukaani.org/xz/) |
| PCRE2 | 10.42, in R, grDevices | 10.42, in R | BSD-3-Clause | [source](https://github.com/PCRE2Project/pcre2) |
| TRE | in R | not found | BSD-2-Clause | part of R's source |
| ICU | 71, in stringi | 73, 74, in R, stringi | Unicode licence (ICU) | [source](https://github.com/unicode-org/icu) |
| FreeType | in R, grDevices, pdftools, ragg, systemfonts, textshaping | in grDevices, pdftools | FreeType License (FTL) or GPL-2.0 | [source](https://freetype.org/) |
| HarfBuzz | in R, grDevices, ragg, systemfonts, textshaping | in textshaping | MIT | [source](https://github.com/harfbuzz/harfbuzz) |
| FriBidi | in R, grDevices, textshaping | not found | LGPL-2.1-or-later | [source](https://github.com/fribidi/fribidi) |
| Pango | in R, grDevices | in grDevices | LGPL-2.1-or-later | [source](https://gitlab.gnome.org/GNOME/pango) |
| GLib | in R, grDevices | not found | LGPL-2.1-or-later | [source](https://gitlab.gnome.org/GNOME/glib) |
| cairo | 1.17.6, in R, grDevices | in grDevices | LGPL-2.1 or MPL-1.1 | [source](https://cairographics.org/) |
| pixman | 0.42.2, in R, grDevices | in grDevices | MIT | [source](https://gitlab.freedesktop.org/pixman/pixman) |
| Fontconfig | in R, grDevices, pdftools | in grDevices | Fontconfig (MIT-style) | [source](https://gitlab.freedesktop.org/fontconfig/fontconfig) |
| Expat | in R, grDevices, pdftools | not found | MIT | [source](https://github.com/libexpat/libexpat) |
| libpng | 1.6.39, 1.6.40, 1.6.44, in R, grDevices, pdftools, ragg, systemfonts, textshaping | 1.6.40, in grDevices, pdftools, ragg, systemfonts, textshaping | libpng License | [source](http://www.libpng.org/pub/png/libpng.html) |
| libjpeg-turbo | in R, grDevices, pdftools, qpdf, ragg | 3.0.0, in pdftools | IJG, BSD-3-Clause and Zlib | [source](https://github.com/libjpeg-turbo/libjpeg-turbo) |
| libtiff | 4.5.0, in R, grDevices, pdftools, ragg | 4.5.1, in grDevices, pdftools, ragg | libtiff (BSD-style) | [source](https://gitlab.com/libtiff/libtiff) |
| libwebp | in R, grDevices, ragg | in grDevices, ragg | BSD-3-Clause | [source](https://chromium.googlesource.com/webm/libwebp) |
| Little CMS (lcms2) | in pdftools | 2.15, in pdftools | MIT | [source](https://github.com/mm2/Little-CMS) |
| OpenJPEG | in pdftools | in pdftools | BSD-2-Clause | [source](https://github.com/uclouvain/openjpeg) |
| Poppler | in pdftools | in pdftools | GPL-2.0-or-later | [source](https://poppler.freedesktop.org/) |
| qpdf | in qpdf | 11.7.0, in qpdf | Apache-2.0 | [source](https://github.com/qpdf/qpdf) |
| V8 (JavaScript engine) | 12.7.224.16, in V8 | 11.9.169.6, in V8 | BSD-3-Clause | [source](https://chromium.googlesource.com/v8/v8) |
| ReadStat | in haven | in haven | MIT | [source](https://github.com/WizardMac/ReadStat) |
| NLopt | in nloptr | in nloptr | LGPL-2.1-or-later (parts MIT) | [source](https://github.com/stevengj/nlopt) |
| miniz | in nanoparquet, zip | in nanoparquet, zip | MIT | [source](https://github.com/richgel999/miniz) |
| Zstandard | in nanoparquet, pdftools, ragg | in R, grDevices, nanoparquet, ragg | BSD-3-Clause or GPL-2.0 | [source](https://github.com/facebook/zstd) |

## How R was built, and files copied beside it

### macOS (Apple silicon), as in Statoryo 0.3.0-beta.2

R 4.3.3 is CRAN's build for macOS ([R-4.3.3-arm64.pkg](https://cran.r-project.org/bin/macosx/big-sur-arm64/base/)), and the R packages are CRAN's macOS builds. A few packages CRAN no longer builds for R 4.3 at the version the engine needs are compiled from CRAN's source. The libraries listed above come inside CRAN's builds, which use CRAN's macOS libraries ([mac.r-project.org](https://mac.r-project.org/bin/), build recipes in [R-macos/recipes](https://github.com/R-macos/recipes)).

| Part | Licence | Source |
|---|---|---|
| GCC run-time libraries (libgfortran, libgcc_s, libquadmath), in R/lib | GPL-3.0 with the GCC Runtime Library Exception; libquadmath LGPL-2.1 | [GCC](https://gcc.gnu.org/) (CRAN's build: [mac.r-project.org/tools](https://mac.r-project.org/tools/)) |
| LLVM OpenMP run-time (libomp), in R/lib | Apache-2.0 WITH LLVM-exception | [llvm-project](https://github.com/llvm/llvm-project/tree/main/openmp) |
| Tcl/Tk (libtcl8.6.dylib, libtk8.6.dylib), in lib | Tcl/Tk License (BSD-style) | [tcl.tk](https://www.tcl.tk/software/tcltk/) |

### Windows (x64), as in Statoryo 0.3.0-beta.1

R 4.3.3 is CRAN's build for Windows ([R-4.3.3-win.exe](https://cran.r-project.org/bin/windows/base/old/4.3.3/)), and the R packages are CRAN's Windows builds; a few CRAN no longer builds for R 4.3 at the version the engine needs are compiled from CRAN's source with the same tools. CRAN builds them with Rtools43, whose compilers and libraries (the libraries listed above) are published with their sources at [Rtools43](https://cran.r-project.org/bin/windows/Rtools/rtools43/rtools.html).

| Part | Licence | Source |
|---|---|---|
| GCC run-time (built into R and the packages) | GPL-3.0 with the GCC Runtime Library Exception | [GCC](https://gcc.gnu.org/) |
| MinGW-w64 run-time (built into R and the packages) | ZPL-2.1 and public domain | [mingw-w64](https://www.mingw-w64.org/) |
| Tcl/Tk 8.6, in R/Tcl | Tcl/Tk License (BSD-style) | [tcl.tk](https://www.tcl.tk/software/tcltk/) |

## Quarto and the tools it bundles

| Part | Licence | Source |
|---|---|---|
| Quarto 1.11.10 | MIT | [quarto-cli](https://github.com/quarto-dev/quarto-cli/tree/v1.11.10) |
| Pandoc (bundled with Quarto) | GPL-2.0-or-later | [pandoc](https://github.com/jgm/pandoc) |
| Typst (bundled with Quarto) | Apache-2.0 | [typst](https://github.com/typst/typst) |
| Deno (bundled with Quarto) | MIT | [deno](https://github.com/denoland/deno) |
| Dart Sass (bundled with Quarto) | MIT | [dart-sass](https://github.com/sass/dart-sass) |
| esbuild (bundled with Quarto) | MIT | [esbuild](https://github.com/evanw/esbuild) |

Quarto's own notices are in the installed app, in `runtime/quarto/share/COPYRIGHT` and `COPYING.md`.

## The desktop program

Statoryo's desktop program is built with [Tauri](https://tauri.app/) and the Rust crates and JavaScript
packages below, each under the licence shown (as in the current version's source). Their source code and full licence texts are on
[crates.io](https://crates.io/) and [npm](https://www.npmjs.com/) under the same name and version. The
program shows its pages with the system's web view (WebKit on macOS, Microsoft Edge WebView2 on
Windows), which is part of the operating system and not included.

### Rust crates (379)

- **Apache-2.0 OR MIT** (217): ahash 0.8.17, allocator-api2 0.2.22, anyhow 1.0.105, apple-native-keyring-store 1.0.3 (macOS (Apple silicon) only), async-compression 0.4.54, atomic-waker 1.1.2, base64 0.23.1, bit-set 0.11.1, bit-set 0.8.0, bit-vec 0.10.2, bit-vec 0.8.0, bitflags 2.13.2, block-buffer 0.12.3, bytecount 0.6.9, camino 1.2.6, cargo-platform 0.3.3, cfg-if 1.0.5, chrono 0.4.46, cmov 0.5.4, compression-codecs 0.4.49, compression-core 0.4.34, const-oid 0.10.3, cookie 0.18.4, core-foundation 0.10.1 (macOS (Apple silicon) only), core-foundation-sys 0.8.7 (macOS (Apple silicon) only), core-graphics 0.25.0 (macOS (Apple silicon) only), core-graphics-types 0.2.0 (macOS (Apple silicon) only), cpufeatures 0.3.2, crc32fast 1.5.6, crossbeam-channel 0.5.17, crossbeam-utils 0.8.23, crypto-common 0.2.2, ctor 1.0.15, ctutils 0.4.9, deranged 0.5.9, digest 0.11.3, dirs 7.0.0, dirs-sys 0.5.0, displaydoc 0.2.7, dtoa 1.0.11, dyn-clone 1.0.20, email_address 0.2.10, embed_plist 1.2.2 (macOS (Apple silicon) only), equivalent 1.0.3, erased-serde 0.4.12, errno 0.3.15 (macOS (Apple silicon) only), fallible-iterator 0.3.0, fallible-streaming-iterator 0.1.9, fastrand 2.5.0, fdeflate 0.3.7, filetime 0.2.30 (macOS (Apple silicon) only), flate2 1.1.11, fnv 1.0.7, foreign-types 0.5.0 (macOS (Apple silicon) only), foreign-types-macros 0.2.4 (macOS (Apple silicon) only), foreign-types-shared 0.3.1 (macOS (Apple silicon) only), form_urlencoded 1.2.3, futures-channel 0.3.34, futures-core 0.3.34, futures-macro 0.3.34, futures-sink 0.3.34, futures-task 0.3.34, futures-util 0.3.34, getrandom 0.2.17, getrandom 0.3.4, getrandom 0.4.4, glob 0.3.4, half 2.7.1, hashbrown 0.12.3, hashbrown 0.17.2, hashlink 0.12.3, heck 0.5.0, hmac 0.13.0, html5ever 0.40.1, http 1.6.0, httparse 1.10.1, httpdate 1.0.4, hybrid-array 0.4.16, iana-time-zone 0.1.65 (macOS (Apple silicon) only), ident_case 1.0.1, idna 1.1.0, idna_adapter 1.2.2, indexmap 1.9.3, indexmap 2.15.0, ipnet 2.12.3, itoa 1.0.19, json-patch 5.0.0, jsonptr 0.8.2, keyboard-types 0.8.3, keyring 4.2.0, keyring-core 1.1.0, lexical-core 1.0.6, lexical-parse-float 1.0.6, lexical-parse-integer 1.0.6, lexical-util 1.0.7, lexical-write-float 1.0.6, lexical-write-integer 1.0.6, libc 0.2.191, lock_api 0.4.14, log 0.4.35, markup5ever 0.40.0, mime 0.3.18, muda 0.22.3, num-bigint 0.4.8, num-bigint 0.5.1, num-cmp 0.1.0, num-complex 0.4.6, num-conv 0.2.2, num-integer 0.1.47, num-traits 0.2.19, once_cell 1.21.4, osakit 0.3.1 (macOS (Apple silicon) only), parking_lot 0.12.5, parking_lot_core 0.9.12, percent-encoding 2.3.2, pin-project-lite 0.2.19, png 0.18.1, powerfmt 0.2.1, proc-macro-crate 3.5.0, proc-macro2 1.0.107, quote 1.0.47, ref-cast 1.0.27, ref-cast-impl 1.0.27, regex 1.13.2, regex-automata 0.4.19, regex-syntax 0.8.12, regress 0.12.0, reqwest 0.13.5, rustc-hash 2.1.5, rustls-pki-types 1.16.0, rustls-platform-verifier 0.7.1, scopeguard 1.2.0, security-framework 3.7.0 (macOS (Apple silicon) only), security-framework-sys 2.17.0 (macOS (Apple silicon) only), semver 1.0.28, seq-macro 0.3.6, serde 1.0.230, serde-untagged 0.1.9, serde_core 1.0.230, serde_derive 1.0.230, serde_derive_internals 0.29.1, serde_json 1.0.157, serde_path_to_error 0.1.20, serde_repr 0.1.21, serde_spanned 1.1.3, serde_with 3.25.0, serde_with_macros 3.25.0, serialize-to-javascript 0.1.2, serialize-to-javascript-impl 0.1.2, servo_arc 0.5.0, sha2 0.11.3, siphasher 1.0.5, smallvec 1.16.6, socket2 0.6.7, stable_deref_trait 1.2.1, string_cache 0.11.0, syn 2.0.119, syn 3.0.10, system-configuration 0.8.0 (macOS (Apple silicon) only), system-configuration-sys 0.6.0 (macOS (Apple silicon) only), tar 0.4.47 (macOS (Apple silicon) only), tauri 2.13.1, tauri-codegen 2.8.1, tauri-macros 2.8.1, tauri-plugin-dialog 2.9.0, tauri-plugin-fs 2.8.0, tauri-plugin-updater 2.14.1, tauri-runtime 2.13.1, tauri-runtime-wry 2.14.0, tauri-utils 2.11.1, tempfile 3.27.0, tendril 0.5.1, thiserror 2.0.21, thiserror-impl 2.0.21, time 0.3.55, time-core 0.1.9, time-macros 0.2.32, tokio-rustls 0.26.6, toml 1.2.3+spec-1.1.0, toml_datetime 1.1.3+spec-1.1.0, toml_edit 0.25.22+spec-1.1.0, toml_parser 1.1.7+spec-1.1.0, toml_writer 1.2.0+spec-1.1.0, typed-path 0.13.0 (Windows (x64) only), typeid 1.0.3, typenum 1.20.1, unicode-segmentation 1.14.0 (Windows (x64) only), url 2.5.9, utf8_iter 1.1.0, utf_types 1.0.0, uuid 1.29.3, web-time 1.1.0, web_atoms 0.3.0, window-vibrancy 0.8.1, windows 0.62.2 (Windows (x64) only), windows-collections 0.3.2 (Windows (x64) only), windows-core 0.62.2 (Windows (x64) only), windows-future 0.3.2 (Windows (x64) only), windows-implement 0.60.2 (Windows (x64) only), windows-interface 0.59.3 (Windows (x64) only), windows-link 0.101.0 (Windows (x64) only), windows-link 0.2.1 (Windows (x64) only), windows-native-keyring-store 1.1.0 (Windows (x64) only), windows-numerics 0.3.1 (Windows (x64) only), windows-registry 0.101.0 (Windows (x64) only), windows-result 0.101.0 (Windows (x64) only), windows-result 0.4.1 (Windows (x64) only), windows-strings 0.101.0 (Windows (x64) only), windows-strings 0.5.1 (Windows (x64) only), windows-sys 0.101.0 (Windows (x64) only), windows-sys 0.61.2 (Windows (x64) only), windows-threading 0.2.1 (Windows (x64) only), windows-version 0.1.7 (Windows (x64) only), wry 0.58.2, xattr 1.7.0 (macOS (Apple silicon) only), zeroize 1.9.2, zeroize_derive 1.5.0 (Windows (x64) only)
- **MIT** (74): atoi 3.1.1, block2 0.6.2 (macOS (Apple silicon) only), bytes 1.12.2, cargo_metadata 0.23.1, cfb 0.14.0, darling 0.24.1, darling_core 0.24.1, darling_macro 0.24.1, data-encoding 2.11.1, derive_more 2.1.1, derive_more-impl 2.1.1, dom_query 0.30.0, fancy-regex 0.20.2, fluent-uri 0.4.1, http-body 1.1.0, http-body-util 0.1.5, hyper 1.13.1, hyper-util 0.1.22, ico 0.6.0, infer 0.22.0, jsonschema 0.64.1, jsonschema-macros 0.64.1, jsonschema-macros-core 0.64.1, jsonschema-regex 0.64.1, jsonschema-value 0.64.1, libm 0.2.16, libsqlite3-sys 0.41.0, micromap 0.3.0, minisign-verify 0.3.2, mio 1.2.6, new_debug_unreachable 1.0.6, objc2 0.6.5 (macOS (Apple silicon) only), objc2-encode 4.1.0 (macOS (Apple silicon) only), objc2-foundation 0.3.2 (macOS (Apple silicon) only), outref 0.5.2, phf 0.14.0, phf_generator 0.14.0, phf_macros 0.14.0, phf_shared 0.14.0, plist 1.10.5, precomputed-hash 0.1.1, quick-xml 0.42.0, referencing 0.64.1, rfd 0.18.0, rusqlite 0.44.0, schemars 0.8.22, schemars_derive 0.8.22, simd-adler32 0.3.10, slab 0.4.12, strsim 0.11.1, strum 0.28.0, strum_macros 0.28.0, synstructure 0.14.0, tokio 1.54.2, tokio-macros 2.7.2, tokio-util 0.7.20, tower 0.5.3, tower-http 0.6.11, tower-layer 0.3.3, tower-service 0.3.3, tracing 0.1.45, tracing-core 0.1.37, try-lock 0.2.5, twox-hash 2.1.5, urlpattern 0.6.0, uuid-simd 0.8.0, vsimd 0.8.0, want 0.3.2, webview2-com 0.39.1 (Windows (x64) only), webview2-com-macros 0.8.1 (Windows (x64) only), webview2-com-sys 0.39.1 (Windows (x64) only), winnow 1.0.5, zip 9.10.1 (Windows (x64) only), zmij 1.0.23
- **Apache-2.0** (22): anthropic 0.4.0, anthropic-wire-derive 0.1.0, arrow-buffer 60.2.0, arrow-cast 60.2.0, arrow-cmp 60.2.0, arrow-data 60.2.0, arrow-ipc 60.2.0, arrow-ord 60.2.0, arrow-schema 60.2.0, arrow-select 60.2.0, codespace 0.1.1, flatbuffers 25.12.19, json-serde 1.1.1, parquet 60.2.0, serde_tokenstream 0.3.0, sync_wrapper 1.0.3, tao 0.38.0, typespace 0.2.0, typify 0.11.0, typify-impl 0.11.0, typify-macro 0.11.0, unicode-general-category 1.1.0
- **Unicode-3.0** (18): icu_collections 2.4.0, icu_locale_core 2.4.0, icu_normalizer 2.4.0, icu_normalizer_data 2.4.0, icu_properties 2.4.0, icu_properties_data 2.4.0, icu_provider 2.4.0, litemap 0.8.3, potential_utf 0.1.6, tinystr 0.8.5, writeable 0.6.4, yoke 0.8.4, yoke-derive 0.8.4, zerofrom 0.1.8, zerofrom-derive 0.1.8, zerotrie 0.2.5, zerovec 0.11.9, zerovec-derive 0.11.7
- **Apache-2.0 OR MIT OR Zlib** (11): dispatch2 0.3.1 (macOS (Apple silicon) only), miniz_oxide 0.8.9, miniz_oxide 0.9.1, objc2-app-kit 0.3.2 (macOS (Apple silicon) only), objc2-core-foundation 0.3.2 (macOS (Apple silicon) only), objc2-exception-helper 0.1.1 (macOS (Apple silicon) only), objc2-osa-kit 0.3.2 (macOS (Apple silicon) only), objc2-quartz-core 0.3.2 (macOS (Apple silicon) only), objc2-uniform-type-identifiers 0.3.2 (macOS (Apple silicon) only), objc2-web-kit 0.3.2 (macOS (Apple silicon) only), raw-window-handle 0.6.2
- **MIT OR Unlicense** (6): aho-corasick 1.1.5, byteorder 1.5.1, memchr 2.8.4, same-file 1.0.6, walkdir 2.5.1, winapi-util 0.1.11 (Windows (x64) only)
- **MPL-2.0** (6): cssparser 0.38.0, cssparser-macros 0.7.1, dtoa-short 0.3.5, option-ext 0.2.0, selectors 0.41.0, version-ranges 0.1.3
- **BSD-3-Clause** (4): alloc-no-stdlib 3.0.0, alloc-stdlib 0.3.0, snap 1.1.2, subtle 2.6.1
- **Apache-2.0 AND MIT** (2): arrow-array 60.2.0, dpi 0.1.2
- **Apache-2.0 OR BSD-2-Clause OR MIT** (2): zerocopy 0.8.66, zerocopy-derive 0.8.66
- **Apache-2.0 OR CC0-1.0 OR MIT-0** (2): constant_time_eq 0.6.2 (Windows (x64) only), dunce 1.0.5
- **Apache-2.0 OR ISC OR MIT** (2): hyper-rustls 0.27.11, rustls 0.23.49
- **ISC** (2): rustls-webpki 0.103.17, untrusted 0.9.0
- **(MIT OR Apache-2.0) AND Unicode-3.0** (1): unicode-ident 1.0.27
- **0BSD OR Apache-2.0 OR MIT** (1): adler2 2.0.1
- **Apache-2.0 AND ISC** (1): ring 0.17.14
- **Apache-2.0 OR BSL-1.0** (1): ryu 1.0.23
- **Apache-2.0 WITH LLVM-exception OR Apache-2.0 OR MIT** (1): rustix 1.1.6 (macOS (Apple silicon) only)
- **BSD-3-Clause AND MIT** (1): brotli 9.1.6
- **BSD-3-Clause OR MIT** (1): brotli-decompressor 6.4.2
- **ISC AND (Apache-2.0 OR ISC)** (1): aws-lc-rs 1.20.0
- **ISC AND (Apache-2.0 OR ISC) AND Apache-2.0 AND MIT AND BSD-3-Clause AND (Apache-2.0 OR ISC OR MIT) AND (Apache-2.0 OR ISC OR MIT-0)** (1): aws-lc-sys 0.48.0
- **MIT-0** (1): borrow-or-share 0.2.4
- **Zlib** (1): foldhash 0.2.0

### JavaScript packages (106)

- **MIT** (87): @babel/runtime 7.29.20, @floating-ui/core 1.8.1, @floating-ui/dom 1.8.1, @floating-ui/react-dom 2.1.10, @floating-ui/utils 0.2.13, @radix-ui/react-arrow 1.1.21, @radix-ui/react-collection 1.2.4, @radix-ui/react-compose-refs 1.1.7, @radix-ui/react-context 1.3.2, @radix-ui/react-dialog 1.3.6, @radix-ui/react-direction 1.2.2, @radix-ui/react-dismissable-layer 1.2.5, @radix-ui/react-dropdown-menu 2.3.1, @radix-ui/react-focus-guards 1.2.2, @radix-ui/react-focus-scope 1.3.5, @radix-ui/react-id 1.1.7, @radix-ui/react-menu 2.3.1, @radix-ui/react-popper 1.5.1, @radix-ui/react-portal 1.3.1, @radix-ui/react-presence 1.1.15, @radix-ui/react-primitive 2.2.4, @radix-ui/react-roving-focus 1.2.6, @radix-ui/react-slot 1.5.4, @radix-ui/react-tabs 1.2.6, @radix-ui/react-tooltip 1.5.1, @radix-ui/react-use-callback-ref 1.1.7, @radix-ui/react-use-controllable-state 1.3.4, @radix-ui/react-use-effect-event 0.0.7, @radix-ui/react-use-is-hydrated 0.1.5, @radix-ui/react-use-layout-effect 1.1.6, @radix-ui/react-use-size 1.1.8, @radix-ui/react-visually-hidden 1.2.17, @radix-ui/utils 0.0.6, @tanstack/query-core 5.108.8, @tanstack/react-query 5.108.8, @tanstack/react-virtual 3.15.4, @tanstack/virtual-core 3.22.2, @types/d3-color 3.1.3, @types/d3-drag 3.0.7, @types/d3-interpolate 3.0.4, @types/d3-selection 3.0.14, @types/d3-transition 3.0.9, @types/d3-zoom 3.0.9, @types/pako 2.0.4, @types/raf 3.4.3, @types/react 19.3.4, @types/react-dom 19.3.0, @types/trusted-types 2.0.7, @xyflow/react 13.1.0, @xyflow/system 1.0.2, base64-arraybuffer 1.0.2, canvg 3.0.11, classcat 5.0.5, clsx 2.1.1, core-js 3.52.0, css-line-break 2.1.0, cssesc 3.0.0, csstype 3.2.4, detect-node-es 1.1.0, fast-png 6.4.0, fflate 0.8.4, get-nonce 1.0.1, html2canvas 1.4.1, iobuffer 5.4.0, jspdf 4.2.1, performance-now 2.1.0, raf 3.4.1, react 19.3.1, react-compiler-runtime 1.0.0, react-dom 19.3.1, react-remove-scroll 2.7.2, react-remove-scroll-bar 2.3.9, react-style-singleton 2.2.3, regenerator-runtime 0.13.11, rgbcolor 1.0.1, scheduler 0.28.0, specificity 0.4.1, stackblur-canvas 2.7.0, svg-pathdata 6.0.3, svg2pdf.js 2.10.0, svgpath 2.7.3, tailwind-merge 3.7.3, text-segmentation 1.0.3, use-callback-ref 1.3.3, use-sidecar 1.1.3, utrie 1.0.2, zustand 5.1.0
- **ISC** (9): d3-color 3.1.1, d3-dispatch 3.0.2, d3-drag 3.0.1, d3-interpolate 3.0.2, d3-selection 3.0.1, d3-timer 3.0.2, d3-transition 3.0.2, d3-zoom 3.0.1, lucide-react 1.94.0
- **Apache-2.0 OR MIT** (2): @tauri-apps/api 2.13.0, @tauri-apps/plugin-dialog 2.9.0
- **OFL-1.1** (2): @fontsource-variable/inter 5.3.2, @fontsource-variable/jetbrains-mono 5.3.1
- **0BSD** (1): tslib 2.9.1
- **Apache-2.0** (1): class-variance-authority 0.7.1
- **Apache-2.0 OR MPL-2.0** (1): dompurify 3.5.2
- **BSD-3-Clause** (1): d3-ease 3.0.2
- **EPL-2.0 OR GPL-3.0-or-later** (1): elkjs 0.12.2
- **MIT AND Zlib** (1): pako 2.2.0
