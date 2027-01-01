# Third-party software in Statoryo

Statoryo includes the software below, made by others. Each part is used under its own licence,
and the Statoryo licence does not limit the rights those licences give you. Several parts, R among
them, are under the GNU General Public License (GPL): you may get their source code from the places
listed here. You can also ask for a copy of the source code of any GPL part, as it is in a Statoryo
release, through this repository's Issues page; this offer is valid for three years after that
release.

The R program and packages run as a separate program that Statoryo starts; they are not built into
Statoryo's own program.

This list was made from the linux-x64 runtime of Statoryo (R 4.3.3, 144 R packages, Quarto 1.11.10).
The other platforms bundle R and Quarto of the same versions and the same R packages, from CRAN's
builds for that platform; their versions can differ slightly from those listed.

## R

R 4.3.3, GPL-2 | GPL-3, copyright The R Core Team and others.
Source: [R-4.3.3.tar.gz](https://cran.r-project.org/src/base/R-4/R-4.3.3.tar.gz). This build uses Ubuntu's R (source package `r-base` 4.3.3-2build2, [source](https://launchpad.net/ubuntu/+source/r-base/4.3.3-2build2)).

## R packages

| Package | Version | Licence | Source |
|---|---|---|---|
| askpass | 1.2.0 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/askpass/askpass_1.2.0.tar.gz) |
| backports | 1.4.1 | GPL-2 or GPL-3 | [CRAN](https://cran.r-project.org/src/contrib/Archive/backports/backports_1.4.1.tar.gz) |
| base64enc | 0.1-3 | GPL-2 or GPL-3 | [CRAN](https://cran.r-project.org/src/contrib/Archive/base64enc/base64enc_0.1-3.tar.gz) |
| BayesFactor | 0.9.12-4.7 | GPL-2 | [CRAN](https://cran.r-project.org/src/contrib/Archive/BayesFactor/BayesFactor_0.9.12-4.7.tar.gz) |
| bit | 4.0.5 | GPL-2 or GPL-3 | [CRAN](https://cran.r-project.org/src/contrib/Archive/bit/bit_4.0.5.tar.gz) |
| bit64 | 4.0.5 | GPL-2 or GPL-3 | [CRAN](https://cran.r-project.org/src/contrib/Archive/bit64/bit64_4.0.5.tar.gz) |
| boot | 1.3-30 | Unlimited | [CRAN](https://cran.r-project.org/src/contrib/Archive/boot/boot_1.3-30.tar.gz) |
| brio | 1.1.5 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/brio/brio_1.1.5.tar.gz) |
| broom | 1.0.5 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/broom/broom_1.0.5.tar.gz) |
| bslib | 0.6.1 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/bslib/bslib_0.6.1.tar.gz) |
| cachem | 1.0.8 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/cachem/cachem_1.0.8.tar.gz) |
| callr | 3.8.0 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/callr/callr_3.8.0.tar.gz) |
| cellranger | 1.1.0 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/cellranger/cellranger_1.1.0.tar.gz) |
| cli | 3.6.6 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/cli/cli_3.6.6.tar.gz) |
| clipr | 0.8.0 | GPL-3 | [CRAN](https://cran.r-project.org/src/contrib/Archive/clipr/clipr_0.8.0.tar.gz) |
| coda | 0.19-4.1 | GPL (>= 2) | [CRAN](https://cran.r-project.org/src/contrib/Archive/coda/coda_0.19-4.1.tar.gz) |
| colorspace | 2.1-0 | BSD_3_clause + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/colorspace/colorspace_2.1-0.tar.gz) |
| contfrac | 1.1-12 | GPL-2 | [CRAN](https://cran.r-project.org/src/contrib/Archive/contfrac/contfrac_1.1-12.tar.gz) |
| cpp11 | 0.5.5 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/cpp11/cpp11_0.5.5.tar.gz) |
| crayon | 1.5.2 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/crayon/crayon_1.5.2.tar.gz) |
| curl | 5.2.0 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/curl/curl_5.2.0.tar.gz) |
| desc | 1.4.3 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/desc/desc_1.4.3.tar.gz) |
| deSolve | 1.40 | GPL (>= 2) | [CRAN](https://cran.r-project.org/src/contrib/Archive/deSolve/deSolve_1.40.tar.gz) |
| DiagrammeR | 1.0.12 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/DiagrammeR/DiagrammeR_1.0.12.tar.gz) |
| DiagrammeRsvg | 0.1 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/DiagrammeRsvg/DiagrammeRsvg_0.1.tar.gz) |
| diffobj | 0.3.5 | GPL-2 or GPL-3 | [CRAN](https://cran.r-project.org/src/contrib/Archive/diffobj/diffobj_0.3.5.tar.gz) |
| digest | 0.6.34 | GPL (>= 2) | [CRAN](https://cran.r-project.org/src/contrib/Archive/digest/digest_0.6.34.tar.gz) |
| dplyr | 1.1.4 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/dplyr/dplyr_1.1.4.tar.gz) |
| ellipsis | 0.3.2 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/ellipsis/ellipsis_0.3.2.tar.gz) |
| elliptic | 1.4-0 | GPL-2 | [CRAN](https://cran.r-project.org/src/contrib/Archive/elliptic/elliptic_1.4-0.tar.gz) |
| evaluate | 1.0.5 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/evaluate/evaluate_1.0.5.tar.gz) |
| fansi | 1.0.5 | GPL-2 or GPL-3 | [CRAN](https://cran.r-project.org/src/contrib/Archive/fansi/fansi_1.0.5.tar.gz) |
| farver | 2.1.1 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/farver/farver_2.1.1.tar.gz) |
| fastmap | 1.1.1 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/fastmap/fastmap_1.1.1.tar.gz) |
| fontawesome | 0.5.2 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/fontawesome/fontawesome_0.5.2.tar.gz) |
| forcats | 1.0.0 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/forcats/forcats_1.0.0.tar.gz) |
| fs | 1.6.3 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/fs/fs_1.6.3.tar.gz) |
| generics | 0.1.3 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/generics/generics_0.1.3.tar.gz) |
| ggplot2 | 3.4.4 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/ggplot2/ggplot2_3.4.4.tar.gz) |
| glue | 1.7.0 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/glue/glue_1.7.0.tar.gz) |
| GPArotation | 2026.8-2 | GPL (>= 2) | [CRAN](https://cran.r-project.org/src/contrib/Archive/GPArotation/GPArotation_2026.8-2.tar.gz) |
| gtable | 0.3.4 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/gtable/gtable_0.3.4.tar.gz) |
| haven | 2.6.1 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/haven/haven_2.6.1.tar.gz) |
| highr | 0.10 | GPL | [CRAN](https://cran.r-project.org/src/contrib/Archive/highr/highr_0.10.tar.gz) |
| hms | 1.1.3 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/hms/hms_1.1.3.tar.gz) |
| htmltools | 0.5.7 | GPL (>= 2) | [CRAN](https://cran.r-project.org/src/contrib/Archive/htmltools/htmltools_0.5.7.tar.gz) |
| htmlwidgets | 1.6.4 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/htmlwidgets/htmlwidgets_1.6.4.tar.gz) |
| hypergeo | 1.2-13 | GPL-2 | [CRAN](https://cran.r-project.org/src/contrib/Archive/hypergeo/hypergeo_1.2-13.tar.gz) |
| igraph | 2.3.4 | GPL (>= 2) | [CRAN](https://cran.r-project.org/src/contrib/Archive/igraph/igraph_2.3.4.tar.gz) |
| isoband | 0.2.7 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/isoband/isoband_0.2.7.tar.gz) |
| jquerylib | 0.1.4 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/jquerylib/jquerylib_0.1.4.tar.gz) |
| jsonlite | 2.0.0 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/jsonlite/jsonlite_2.0.0.tar.gz) |
| knitr | 1.45 | GPL | [CRAN](https://cran.r-project.org/src/contrib/Archive/knitr/knitr_1.45.tar.gz) |
| labeling | 0.4.3 | MIT + file LICENSE or Unlimited | [CRAN](https://cran.r-project.org/src/contrib/Archive/labeling/labeling_0.4.3.tar.gz) |
| lattice | 0.22-5 | GPL (>= 2) | [CRAN](https://cran.r-project.org/src/contrib/Archive/lattice/lattice_0.22-5.tar.gz) |
| lavaan | 0.6-17 | GPL (>= 2) | [CRAN](https://cran.r-project.org/src/contrib/Archive/lavaan/lavaan_0.6-17.tar.gz) |
| lifecycle | 1.0.4 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/lifecycle/lifecycle_1.0.4.tar.gz) |
| lme4 | 1.1-35.5 | GPL (>= 2) | [CRAN](https://cran.r-project.org/src/contrib/Archive/lme4/lme4_1.1-35.5.tar.gz) |
| lmerTest | 3.1-3 | GPL (>= 2) | [CRAN](https://cran.r-project.org/src/contrib/Archive/lmerTest/lmerTest_3.1-3.tar.gz) |
| magrittr | 2.0.3 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/magrittr/magrittr_2.0.3.tar.gz) |
| MASS | 7.3-60.0.1 | GPL-2 or GPL-3 | [CRAN](https://cran.r-project.org/src/contrib/Archive/MASS/MASS_7.3-60.0.1.tar.gz) |
| Matrix | 1.6-5 | GPL (>= 2) or file LICENCE | [CRAN](https://cran.r-project.org/src/contrib/Archive/Matrix/Matrix_1.6-5.tar.gz) |
| MatrixModels | 0.5-3 | GPL (>= 2) | [CRAN](https://cran.r-project.org/src/contrib/Archive/MatrixModels/MatrixModels_0.5-3.tar.gz) |
| memoise | 2.0.1 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/memoise/memoise_2.0.1.tar.gz) |
| mgcv | 1.9-1 | GPL (>= 2) | [CRAN](https://cran.r-project.org/src/contrib/Archive/mgcv/mgcv_1.9-1.tar.gz) |
| mice | 3.20.0 | GPL (>= 2) | [CRAN](https://cran.r-project.org/src/contrib/Archive/mice/mice_3.20.0.tar.gz) |
| mime | 0.12 | GPL | [CRAN](https://cran.r-project.org/src/contrib/Archive/mime/mime_0.12.tar.gz) |
| minqa | 1.2.6 | GPL-2 | [CRAN](https://cran.r-project.org/src/contrib/Archive/minqa/minqa_1.2.6.tar.gz) |
| mnormt | 2.1.1 | GPL-2 or GPL-3 | [CRAN](https://cran.r-project.org/src/contrib/Archive/mnormt/mnormt_2.1.1.tar.gz) |
| munsell | 0.5.0 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/munsell/munsell_0.5.0.tar.gz) |
| mvtnorm | 1.2-4 | GPL-2 | [CRAN](https://cran.r-project.org/src/contrib/Archive/mvtnorm/mvtnorm_1.2-4.tar.gz) |
| nanoparquet | 0.5.2 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/nanoparquet/nanoparquet_0.5.2.tar.gz) |
| nlme | 3.1-164 | GPL (>= 2) | [CRAN](https://cran.r-project.org/src/contrib/Archive/nlme/nlme_3.1-164.tar.gz) |
| nloptr | 2.0.3 | LGPL (>= 3) | [CRAN](https://cran.r-project.org/src/contrib/Archive/nloptr/nloptr_2.0.3.tar.gz) |
| nnet | 7.3-19 | GPL-2 or GPL-3 | [CRAN](https://cran.r-project.org/src/contrib/Archive/nnet/nnet_7.3-19.tar.gz) |
| numDeriv | 2016.8-1.1 | GPL-2 | [CRAN](https://cran.r-project.org/src/contrib/Archive/numDeriv/numDeriv_2016.8-1.1.tar.gz) |
| officer | 0.6.4 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/officer/officer_0.6.4.tar.gz) |
| openssl | 2.1.1 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/openssl/openssl_2.1.1.tar.gz) |
| openxlsx | 4.2.9 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/openxlsx/openxlsx_4.2.9.tar.gz) |
| ordinal | 2023.12-4 | GPL (>= 2) | [CRAN](https://cran.r-project.org/src/contrib/Archive/ordinal/ordinal_2023.12-4.tar.gz) |
| otel | 0.3.0 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/otel/otel_0.3.0.tar.gz) |
| pbapply | 1.7-2 | GPL (>= 2) | [CRAN](https://cran.r-project.org/src/contrib/Archive/pbapply/pbapply_1.7-2.tar.gz) |
| pbivnorm | 0.6.0 | GPL (>= 2) | [CRAN](https://cran.r-project.org/src/contrib/Archive/pbivnorm/pbivnorm_0.6.0.tar.gz) |
| pdftools | 3.4.0 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/pdftools/pdftools_3.4.0.tar.gz) |
| pillar | 1.9.0 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/pillar/pillar_1.9.0.tar.gz) |
| pkgbuild | 1.4.3 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/pkgbuild/pkgbuild_1.4.3.tar.gz) |
| pkgconfig | 2.0.3 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/pkgconfig/pkgconfig_2.0.3.tar.gz) |
| pkgload | 1.5.3 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/pkgload/pkgload_1.5.3.tar.gz) |
| praise | 1.0.0 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/praise/praise_1.0.0.tar.gz) |
| prettyunits | 1.2.0 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/prettyunits/prettyunits_1.2.0.tar.gz) |
| processx | 3.10.0 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/processx/processx_3.10.0.tar.gz) |
| progress | 1.2.3 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/progress/progress_1.2.3.tar.gz) |
| ps | 1.9.3 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/ps/ps_1.9.3.tar.gz) |
| psych | 2.6.9 | GPL (>= 2) | [CRAN](https://cran.r-project.org/src/contrib/Archive/psych/psych_2.6.9.tar.gz) |
| purrr | 1.0.2 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/purrr/purrr_1.0.2.tar.gz) |
| pwr | 1.3-0 | GPL (>= 3) | [CRAN](https://cran.r-project.org/src/contrib/Archive/pwr/pwr_1.3-0.tar.gz) |
| qpdf | 1.3.2 | Apache License 2.0 | [CRAN](https://cran.r-project.org/src/contrib/Archive/qpdf/qpdf_1.3.2.tar.gz) |
| quadprog | 1.5-8 | GPL (>= 2) | [CRAN](https://cran.r-project.org/src/contrib/Archive/quadprog/quadprog_1.5-8.tar.gz) |
| R6 | 2.6.1 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/R6/R6_2.6.1.tar.gz) |
| ragg | 1.2.7 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/ragg/ragg_1.2.7.tar.gz) |
| rappdirs | 0.3.3 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/rappdirs/rappdirs_0.3.3.tar.gz) |
| RColorBrewer | 1.1-3 | Apache License 2.0 | [CRAN](https://cran.r-project.org/src/contrib/Archive/RColorBrewer/RColorBrewer_1.1-3.tar.gz) |
| Rcpp | 1.0.12 | GPL (>= 2) | [CRAN](https://cran.r-project.org/src/contrib/Archive/Rcpp/Rcpp_1.0.12.tar.gz) |
| RcppEigen | 0.3.4.0.0 | GPL (>= 2) or file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/RcppEigen/RcppEigen_0.3.4.0.0.tar.gz) |
| readr | 2.2.0 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/readr/readr_2.2.0.tar.gz) |
| readxl | 1.6.0 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/readxl/readxl_1.6.0.tar.gz) |
| rematch | 2.0.0 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/rematch/rematch_2.0.0.tar.gz) |
| rlang | 1.3.0 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/rlang/rlang_1.3.0.tar.gz) |
| rmarkdown | 2.25 | GPL-3 | [CRAN](https://cran.r-project.org/src/contrib/Archive/rmarkdown/rmarkdown_2.25.tar.gz) |
| rpart | 4.1.23 | GPL-2 or GPL-3 | [CRAN](https://cran.r-project.org/src/contrib/Archive/rpart/rpart_4.1.23.tar.gz) |
| rprojroot | 2.0.4 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/rprojroot/rprojroot_2.0.4.tar.gz) |
| rstudioapi | 0.15.0 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/rstudioapi/rstudioapi_0.15.0.tar.gz) |
| S7 | 1.0.1 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/S7/S7_1.0.1.tar.gz) |
| sass | 0.4.8 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/sass/sass_0.4.8.tar.gz) |
| scales | 1.3.0 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/scales/scales_1.3.0.tar.gz) |
| seminr | 2.6.0 | GPL-3 | [CRAN](https://cran.r-project.org/src/contrib/Archive/seminr/seminr_2.6.0.tar.gz) |
| semTools | 0.5-7 | GPL (>= 2) | [CRAN](https://cran.r-project.org/src/contrib/Archive/semTools/semTools_0.5-7.tar.gz) |
| stringi | 1.8.3 | file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/stringi/stringi_1.8.3.tar.gz) |
| stringr | 1.5.1 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/stringr/stringr_1.5.1.tar.gz) |
| survival | 3.5-8 | LGPL (>= 2) | [CRAN](https://cran.r-project.org/src/contrib/Archive/survival/survival_3.5-8.tar.gz) |
| sys | 3.4.2 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/sys/sys_3.4.2.tar.gz) |
| systemfonts | 1.0.5 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/systemfonts/systemfonts_1.0.5.tar.gz) |
| testthat | 3.3.2 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/testthat/testthat_3.3.2.tar.gz) |
| textshaping | 0.3.7 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/textshaping/textshaping_0.3.7.tar.gz) |
| tibble | 3.2.1 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/tibble/tibble_3.2.1.tar.gz) |
| tidyr | 1.3.1 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/tidyr/tidyr_1.3.1.tar.gz) |
| tidyselect | 1.2.0 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/tidyselect/tidyselect_1.2.0.tar.gz) |
| tinytex | 0.49 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/tinytex/tinytex_0.49.tar.gz) |
| tzdb | 0.4.0 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/tzdb/tzdb_0.4.0.tar.gz) |
| ucminf | 1.2.1 | GPL (>= 2) | [CRAN](https://cran.r-project.org/src/contrib/Archive/ucminf/ucminf_1.2.1.tar.gz) |
| utf8 | 1.2.4 | Apache License (== 2.0) or file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/utf8/utf8_1.2.4.tar.gz) |
| uuid | 1.2-0 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/uuid/uuid_1.2-0.tar.gz) |
| V8 | 4.4.1 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/V8/V8_4.4.1.tar.gz) |
| vctrs | 0.6.5 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/vctrs/vctrs_0.6.5.tar.gz) |
| viridisLite | 0.4.2 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/viridisLite/viridisLite_0.4.2.tar.gz) |
| visNetwork | 2.1.4 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/visNetwork/visNetwork_2.1.4.tar.gz) |
| vroom | 1.7.1 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/vroom/vroom_1.7.1.tar.gz) |
| waldo | 0.6.2 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/waldo/waldo_0.6.2.tar.gz) |
| withr | 3.0.3 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/withr/withr_3.0.3.tar.gz) |
| writexl | 2.0.1 | BSD_2_clause + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/writexl/writexl_2.0.1.tar.gz) |
| xfun | 0.41 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/xfun/xfun_0.41.tar.gz) |
| xml2 | 1.3.6 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/xml2/xml2_1.3.6.tar.gz) |
| yaml | 2.3.8 | BSD_3_clause + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/yaml/yaml_2.3.8.tar.gz) |
| zip | 2.3.1 | MIT + file LICENSE | [CRAN](https://cran.r-project.org/src/contrib/Archive/zip/zip_2.3.1.tar.gz) |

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

## System libraries (Linux)

R on Linux loads these libraries, copied beside it from Ubuntu 24.04. Each comes from the Ubuntu
source package named, under that package's licence.

| Ubuntu source package | Libraries |
|---|---|
| [brotli 1.1.0-2ubuntu0.1](https://launchpad.net/ubuntu/+source/brotli/1.1.0-2ubuntu0.1) | libbrotlicommon.so.1, libbrotlidec.so.1, libbrotlienc.so.1 |
| [bzip2 1.0.8-5.1ubuntu0.1](https://launchpad.net/ubuntu/+source/bzip2/1.0.8-5.1ubuntu0.1) | libbz2.so.1.0 |
| [c-ares 1.27.0-1.0ubuntu1.1](https://launchpad.net/ubuntu/+source/c-ares/1.27.0-1.0ubuntu1.1) | libcares.so.2 |
| [cairo 1.18.0-3build1](https://launchpad.net/ubuntu/+source/cairo/1.18.0-3build1) | libcairo.so.2 |
| [curl 8.5.0-2ubuntu10.16](https://launchpad.net/ubuntu/+source/curl/8.5.0-2ubuntu10.16) | libcurl-gnutls.so.4, libcurl.so.4 |
| [cyrus-sasl2 2.1.28+dfsg1-5ubuntu3.1](https://launchpad.net/ubuntu/+source/cyrus-sasl2/2.1.28+dfsg1-5ubuntu3.1) | libsasl2.so.2 |
| [e2fsprogs 1.47.0-2.4~exp1ubuntu4.1](https://launchpad.net/ubuntu/+source/e2fsprogs/1.47.0-2.4~exp1ubuntu4.1) | libcom_err.so.2 |
| [expat 2.6.1-2ubuntu0.6](https://launchpad.net/ubuntu/+source/expat/2.6.1-2ubuntu0.6) | libexpat.so.1 |
| [fontconfig 2.15.0-1.1ubuntu2](https://launchpad.net/ubuntu/+source/fontconfig/2.15.0-1.1ubuntu2) | libfontconfig.so.1 |
| [freetype 2.13.2+dfsg-1ubuntu0.2](https://launchpad.net/ubuntu/+source/freetype/2.13.2+dfsg-1ubuntu0.2) | libfreetype.so.6 |
| [fribidi 1.0.13-3build1](https://launchpad.net/ubuntu/+source/fribidi/1.0.13-3build1) | libfribidi.so.0 |
| [gcc-14 14.2.0-4ubuntu2~24.04.1](https://launchpad.net/ubuntu/+source/gcc-14/14.2.0-4ubuntu2~24.04.1) | libgfortran.so.5, libgomp.so.1, libstdc++.so.6 |
| [glib2.0 2.80.0-6ubuntu3.10](https://launchpad.net/ubuntu/+source/glib2.0/2.80.0-6ubuntu3.10) | libgio-2.0.so.0, libglib-2.0.so.0, libgmodule-2.0.so.0, libgobject-2.0.so.0 |
| [gmp 2:6.3.0+dfsg-2ubuntu6.1](https://launchpad.net/ubuntu/+source/gmp/2:6.3.0+dfsg-2ubuntu6.1) | libgmp.so.10 |
| [gnutls28 3.8.3-1.1ubuntu3.6](https://launchpad.net/ubuntu/+source/gnutls28/3.8.3-1.1ubuntu3.6) | libgnutls.so.30 |
| [graphite2 1.3.14-2ubuntu0.24.04.1](https://launchpad.net/ubuntu/+source/graphite2/1.3.14-2ubuntu0.24.04.1) | libgraphite2.so.3 |
| [harfbuzz 8.3.0-2ubuntu0.1](https://launchpad.net/ubuntu/+source/harfbuzz/8.3.0-2ubuntu0.1) | libharfbuzz.so.0 |
| [icu 74.2-1ubuntu3.3](https://launchpad.net/ubuntu/+source/icu/74.2-1ubuntu3.3) | libicudata.so.74, libicui18n.so.74, libicuuc.so.74 |
| [jbigkit 2.1-6.1ubuntu2](https://launchpad.net/ubuntu/+source/jbigkit/2.1-6.1ubuntu2) | libjbig.so.0 |
| [keyutils 1.6.3-3build1](https://launchpad.net/ubuntu/+source/keyutils/1.6.3-3build1) | libkeyutils.so.1 |
| [krb5 1.20.1-6ubuntu2.10](https://launchpad.net/ubuntu/+source/krb5/1.20.1-6ubuntu2.10) | libgssapi_krb5.so.2, libk5crypto.so.3, libkrb5.so.3, libkrb5support.so.0 |
| [lapack 3.12.0-3build1.1](https://launchpad.net/ubuntu/+source/lapack/3.12.0-3build1.1) | libblas.so.3, liblapack.so.3 |
| [lcms2 2.14-2ubuntu0.1](https://launchpad.net/ubuntu/+source/lcms2/2.14-2ubuntu0.1) | liblcms2.so.2 |
| [lerc 4.0.0+ds-4ubuntu2](https://launchpad.net/ubuntu/+source/lerc/4.0.0+ds-4ubuntu2) | libLerc.so.4 |
| [libbsd 0.12.1-1build1.1](https://launchpad.net/ubuntu/+source/libbsd/0.12.1-1build1.1) | libbsd.so.0 |
| [libdatrie 0.2.13-3build1](https://launchpad.net/ubuntu/+source/libdatrie/0.2.13-3build1) | libdatrie.so.1 |
| [libdeflate 1.19-1build1.1](https://launchpad.net/ubuntu/+source/libdeflate/1.19-1build1.1) | libdeflate.so.0 |
| [libffi 3.4.6-1build1](https://launchpad.net/ubuntu/+source/libffi/3.4.6-1build1) | libffi.so.8 |
| [libice 2:1.0.10-1build3](https://launchpad.net/ubuntu/+source/libice/2:1.0.10-1build3) | libICE.so.6 |
| [libidn2 2.3.7-2build1.1](https://launchpad.net/ubuntu/+source/libidn2/2.3.7-2build1.1) | libidn2.so.0 |
| [libjpeg-turbo 2.1.5-2ubuntu2](https://launchpad.net/ubuntu/+source/libjpeg-turbo/2.1.5-2ubuntu2) | libjpeg.so.8 |
| [libmd 1.1.0-2build1.1](https://launchpad.net/ubuntu/+source/libmd/1.1.0-2build1.1) | libmd.so.0 |
| [libpng1.6 1.6.43-5ubuntu0.7](https://launchpad.net/ubuntu/+source/libpng1.6/1.6.43-5ubuntu0.7) | libpng16.so.16 |
| [libpsl 0.21.2-1.1build1](https://launchpad.net/ubuntu/+source/libpsl/0.21.2-1.1build1) | libpsl.so.5 |
| [libselinux 3.5-2ubuntu2.1](https://launchpad.net/ubuntu/+source/libselinux/3.5-2ubuntu2.1) | libselinux.so.1 |
| [libsm 2:1.2.3-1build3](https://launchpad.net/ubuntu/+source/libsm/2:1.2.3-1build3) | libSM.so.6 |
| [libssh 0.10.6-2ubuntu0.5](https://launchpad.net/ubuntu/+source/libssh/0.10.6-2ubuntu0.5) | libssh.so.4 |
| [libtasn1-6 4.19.0-3ubuntu0.24.04.2](https://launchpad.net/ubuntu/+source/libtasn1-6/4.19.0-3ubuntu0.24.04.2) | libtasn1.so.6 |
| [libthai 0.1.29-2build1](https://launchpad.net/ubuntu/+source/libthai/0.1.29-2build1) | libthai.so.0 |
| [libtirpc 1.3.4+ds-1.1build1](https://launchpad.net/ubuntu/+source/libtirpc/1.3.4+ds-1.1build1) | libtirpc.so.3 |
| [libunistring 1.1-2build1.1](https://launchpad.net/ubuntu/+source/libunistring/1.1-2build1.1) | libunistring.so.5 |
| [libuv1 1.48.0-1.1build1](https://launchpad.net/ubuntu/+source/libuv1/1.48.0-1.1build1) | libuv.so.1 |
| [libwebp 1.3.2-0.4build3](https://launchpad.net/ubuntu/+source/libwebp/1.3.2-0.4build3) | libsharpyuv.so.0, libwebp.so.7 |
| [libx11 2:1.8.7-1ubuntu0.1](https://launchpad.net/ubuntu/+source/libx11/2:1.8.7-1ubuntu0.1) | libX11.so.6 |
| [libxau 1:1.0.9-1build6](https://launchpad.net/ubuntu/+source/libxau/1:1.0.9-1build6) | libXau.so.6 |
| [libxcb 1.15-1ubuntu2](https://launchpad.net/ubuntu/+source/libxcb/1.15-1ubuntu2) | libxcb-render.so.0, libxcb-shm.so.0, libxcb.so.1 |
| [libxdmcp 1:1.1.3-0ubuntu6](https://launchpad.net/ubuntu/+source/libxdmcp/1:1.1.3-0ubuntu6) | libXdmcp.so.6 |
| [libxext 2:1.3.4-1build2](https://launchpad.net/ubuntu/+source/libxext/2:1.3.4-1build2) | libXext.so.6 |
| [libxml2 2.9.14+dfsg-1.3ubuntu3.10](https://launchpad.net/ubuntu/+source/libxml2/2.9.14+dfsg-1.3ubuntu3.10) | libxml2.so.2 |
| [libxrender 1:0.9.10-1.1build1](https://launchpad.net/ubuntu/+source/libxrender/1:0.9.10-1.1build1) | libXrender.so.1 |
| [libxss 1:1.2.3-1build3](https://launchpad.net/ubuntu/+source/libxss/1:1.2.3-1build3) | libXss.so.1 |
| [libxt 1:1.2.1-1.2build1](https://launchpad.net/ubuntu/+source/libxt/1:1.2.1-1.2build1) | libXt.so.6 |
| [libzstd 1.5.5+dfsg2-2ubuntu0.1](https://launchpad.net/ubuntu/+source/libzstd/1.5.5+dfsg2-2ubuntu0.1) | libzstd.so.1 |
| [ncurses 6.4+20240113-1ubuntu2.2](https://launchpad.net/ubuntu/+source/ncurses/6.4+20240113-1ubuntu2.2) | libtinfo.so.6 |
| [nettle 3.9.1-2.2build1.1](https://launchpad.net/ubuntu/+source/nettle/3.9.1-2.2build1.1) | libhogweed.so.6, libnettle.so.8 |
| [nghttp2 1.59.0-1ubuntu0.5](https://launchpad.net/ubuntu/+source/nghttp2/1.59.0-1ubuntu0.5) | libnghttp2.so.14 |
| [nlopt 2.7.1-5build2](https://launchpad.net/ubuntu/+source/nlopt/2.7.1-5build2) | libnlopt.so.0 |
| [nodejs 18.19.1+dfsg-6ubuntu5](https://launchpad.net/ubuntu/+source/nodejs/18.19.1+dfsg-6ubuntu5) | libnode.so.109 |
| [nspr 2:4.35-1.1build1](https://launchpad.net/ubuntu/+source/nspr/2:4.35-1.1build1) | libnspr4.so, libplc4.so, libplds4.so |
| [nss 2:3.98-1ubuntu0.3](https://launchpad.net/ubuntu/+source/nss/2:3.98-1ubuntu0.3) | libnss3.so, libnssutil3.so, libsmime3.so |
| [openjpeg2 2.5.0-2ubuntu0.5](https://launchpad.net/ubuntu/+source/openjpeg2/2.5.0-2ubuntu0.5) | libopenjp2.so.7 |
| [openldap 2.6.10+dfsg-0ubuntu0.24.04.1](https://launchpad.net/ubuntu/+source/openldap/2.6.10+dfsg-0ubuntu0.24.04.1) | liblber.so.2, libldap.so.2 |
| [openssl 3.0.13-0ubuntu3.18](https://launchpad.net/ubuntu/+source/openssl/3.0.13-0ubuntu3.18) | libcrypto.so.3, libssl.so.3 |
| [p11-kit 0.25.3-4ubuntu2.2](https://launchpad.net/ubuntu/+source/p11-kit/0.25.3-4ubuntu2.2) | libp11-kit.so.0 |
| [pango1.0 1.52.1+ds-1ubuntu0.24.04.1](https://launchpad.net/ubuntu/+source/pango1.0/1.52.1+ds-1ubuntu0.24.04.1) | libpango-1.0.so.0, libpangocairo-1.0.so.0, libpangoft2-1.0.so.0 |
| [pcre2 10.42-4ubuntu2.2](https://launchpad.net/ubuntu/+source/pcre2/10.42-4ubuntu2.2) | libpcre2-8.so.0 |
| [pixman 0.42.2-1build1](https://launchpad.net/ubuntu/+source/pixman/0.42.2-1build1) | libpixman-1.so.0 |
| [poppler 24.02.0-1ubuntu9.11](https://launchpad.net/ubuntu/+source/poppler/24.02.0-1ubuntu9.11) | libpoppler-cpp.so.0, libpoppler.so.134 |
| [qpdf 11.9.0-1.1ubuntu0.1](https://launchpad.net/ubuntu/+source/qpdf/11.9.0-1.1ubuntu0.1) | libqpdf.so.29 |
| [readline 8.2-4build1](https://launchpad.net/ubuntu/+source/readline/8.2-4build1) | libreadline.so.8 |
| [rtmpdump 2.4+20151223.gitfa8646d.1-2build7](https://launchpad.net/ubuntu/+source/rtmpdump/2.4+20151223.gitfa8646d.1-2build7) | librtmp.so.1 |
| [tcl8.6 8.6.14+dfsg-1build1](https://launchpad.net/ubuntu/+source/tcl8.6/8.6.14+dfsg-1build1) | libtcl8.6.so |
| [tiff 4.5.1+git230720-4ubuntu2.7](https://launchpad.net/ubuntu/+source/tiff/4.5.1+git230720-4ubuntu2.7) | libtiff.so.6 |
| [tk8.6 8.6.14-1build1](https://launchpad.net/ubuntu/+source/tk8.6/8.6.14-1build1) | libtk8.6.so |
| [util-linux 2.39.3-9ubuntu6.7](https://launchpad.net/ubuntu/+source/util-linux/2.39.3-9ubuntu6.7) | libblkid.so.1, libmount.so.1, libuuid.so.1 |
| [xft 2.3.6-1build1](https://launchpad.net/ubuntu/+source/xft/2.3.6-1build1) | libXft.so.2 |
| [xz-utils 5.6.1+really5.4.5-1ubuntu0.4](https://launchpad.net/ubuntu/+source/xz-utils/5.6.1+really5.4.5-1ubuntu0.4) | liblzma.so.5 |
| [zlib 1:1.3.dfsg-3.1ubuntu2.3](https://launchpad.net/ubuntu/+source/zlib/1:1.3.dfsg-3.1ubuntu2.3) | libz.so.1 |

## The desktop app

Statoryo's desktop program is built with Tauri and other open-source Rust and JavaScript libraries,
under the MIT, Apache-2.0 and similar permissive licences.
