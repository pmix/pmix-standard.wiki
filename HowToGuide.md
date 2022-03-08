## Helpful How To Items

### Using Latexdiff

 * `latexdiff` utility [CPAN project link](https://ctan.org/pkg/latexdiff?lang=en)
 * `git latexdiff` integration [project link](https://gitlab.com/git-latexdiff/git-latexdiff)
 * Helpful how to guide [link](http://www.deanbodenham.com/learn/git-and-latexdiff.html)

Create a PDF diff of the last committed change
```
git latexdiff --main pmix-standard.tex --type=CHANGEBAR HEAD~1
```
