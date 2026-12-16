# README, Write Me! Digital Project Organization and Documentation

_[UC Davis DataLab][datalab]_  
_Winter 2021_  
_Author(s): Victoria Farrar, Pamela Reynolds_  
_Maintainer: Pamela Reynolds <<plreynolds@ucdavis.edu>>_

The reader for this workshop is [here][reader].

This workshop covers best practices for organizing and documenting digital
projects for robust, reproducible research. Topics include data documentation,
metadata at the data and project level, and how to organize file directories.
After the workshop, learners will be able to write a README for a data-driven
project, design a data dictionary (codebook) for a dataset, and use a workflow
diagram to describe how their data is gathered, cleaned, and analyzed. The
workshop includes a studio portion where learners start documenting their own
research projects.

The [slides][slides], README and data dictionary templates, and the Bechdel
test demo project used in the workshop are in the `docs/` folder.

## Updating the Reader

The reader is a single R Markdown file, `index.Rmd`, built with the
[readthedown][readthedown] theme from the rmdformats package. To make changes:

1. Install the R packages `rmarkdown` and `rmdformats`.
2. Edit `index.Rmd`. Put images in `img/`.
3. Run `gen_html.R` from the repo folder. It renders `index.Rmd` to
   `docs/index.html`.
4. Commit and push both `index.Rmd` and `docs/index.html`. The live site is
   served from the `docs/` folder on `main`, so it updates once the push goes
   through.

If you notice learners having trouble with part of the workshop, please open an
issue so it can be addressed next time. Issues are public, so don't include
names or other personal information.

## License

The reader is licensed under [CC BY-NC-SA 4.0][license].

[datalab]: https://datalab.ucdavis.edu/
[reader]: https://ucdavisdatalab.github.io/workshop_how-to-data-documentation/
[slides]: https://ucdavisdatalab.github.io/workshop_how-to-data-documentation/2021-03-04_datadoc-workshop_slides.pdf
[readthedown]: https://github.com/juba/rmdformats
[license]: https://creativecommons.org/licenses/by-nc-sa/4.0/
