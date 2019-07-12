# Style Guidelines #
## Code ##
- Restrict line length to 80 characters (as best as possible).
- Generally pattern code style after Java conventions, as the majority of our code
  is in Java.

## ~~Makefile~~ ##
- ~~Include binaries/executables in the BIN variable.~~
- ~~Include *all* recipes as dependencies to the `all` recipe, except `all` itself
  (obviously).~~
- Why did we even have a Makefile for a Java project? 

## Directories and Filenames ##
- Create subdirectories in the base directory for each major project
  component. The names of these folders should be all lowercase.
- Output binaries/executables to the repository's base directory.
- Prefix the names of test files with `TEST_` in all caps. That way, we can
  filter such files out when we build for distribution. Windows users: while its
  true that Windows filenames aren't case sensitive, the file paths used by OSX
  and \*Nix systems *are*. In the interest of code-portability, please pay
  attention to case when you name your files.

# Database #
If needed for development purposes, information about the structure of the main database can be found [here](../Database-Structure).