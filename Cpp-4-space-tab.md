1. go to the root of your C/C++ folder, inside which your generally keep your C/C++ projects
2. crate a file of name `.clang-format` with following content:
```text
BasedOnStyle: LLVM
IndentWidth: 4
TabWidth: 4
UseTab: Never
```
Done! Now all your C/C++ files inside this folder will have 4 space tab.