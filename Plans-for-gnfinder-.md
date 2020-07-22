# Introduction

`gnfinder` finds names in plain UTF-8 encoded texts. However a user often has to find names in PDF, MS Word, MS Excel files, HTML, images. Sometimes the document is taken from a local storage, and somtimes by URL. GloblNames has a [GNRD](https://gnrd.globalnames.org) service that is able to use such documents, however it would be very useful if we have a command line application or gRPC service that is able to have the same functionality.

This document is a place to discuss ideas about creating `gnfinder+` command line and gRPC tool that is able to normalize local or remote documents or images into UTF-8 texts, send them to gnfinder and return back results. Such program would be then used in GNRD or by itself.

# Language

It would be easier to use Go for such project, because it would mean that gnfinder can be used directly as a library and it would simplify implementation significantly. Go as a language also is a low overhead, highly concurrent, language that suits well for command line applications of such sort.

# Tests

It would be reasonable to reuse [tests from GNRD](https://github.com/GlobalNamesArchitecture/gnrd/tree/master/spec/files) and modify them as needed for the purpose of gnfinder+.

# Libraries

## PDF processing

[PDFCPU](https://github.com/pdfcpu/pdfcpu) can be used as a library within Go projects. It seems to be quite powerful and actively developed. So it would be my first candidate for PDF processing needs. Not sure if the project is able to recognize multi-column PDF documents. Such functionality would help a lot for getting more names from scientific literature.


## MS Word, MS Excel processing

[UNIOFFICE](https://github.com/unidoc/unioffice) seems to be a powerful and actively developed library that can be used in `gnfinder+` project to deal with MS Word and MS Excel texts.


## Images, scanned PDF documents

[GOSSERACT](https://github.com/otiai10/gosseract) uses C++ library binding to Go langugage. The library can use all the power of Tesseract for recognizing texts in images. It seems that the project gives ability to compile `gnfinder+` into a standalone file, however the portability is somewhat decreased, because the project would stop to be a pure Go project.

## Name-finding

[GNFINDER](https://github.com/gnames/gnfinder) can be used for name-finding in normalized UTF-8 texts.