### clang-tidy

Clang-tidy automatically enforces certain aspects of code style and provides warnings for common programming mistakes. It automatically runs on every pull request in the Quokka repo.

For more information, see https://clang.llvm.org/extra/clang-tidy/

### Using clang-tidy on your own computer

The easiest way to use `clang-tidy` on your own computer is to install the `clangd` extension for Visual Studio Code (VSCode): https://marketplace.visualstudio.com/items?itemName=llvm-vs-code-extensions.vscode-clangd

If you aren't already using VSCode, download it here: https://code.visualstudio.com/

### Command-line alternative

You can also run `clang-tidy` from the command line: https://clang.llvm.org/extra/clang-tidy/#using-clang-tidy

To see the clang-tidy warnings that are relevant only to the code changes you've made, you can use the `clang-tidy-diff.py` script: https://clang.llvm.org/extra/doxygen/clang-tidy-diff_8py_source.html