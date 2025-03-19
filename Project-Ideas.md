# IRx

* **Documentation**: https://irx.arxlang.org/
* **License**: BSD 3-Clause: [Link to License](https://opensource.org/licenses/BSD-3-Clause)
* **Code of Conduct**: [Code of Conduct](https://irx.arxlang.org/code_of_conduct)

## Project Idea 1: Extended Data Type Support for IRx

### Abstract

This project aims to extend IRx's capabilities by adding support for additional data types available in ASTx to LLVM-IR. The new data types to be supported include:
- **Floating-point types:** float16, float32, and float128.
- **Boolean type.**
- **Integer types:** int8, int16, and int64.
- **String type.**
- **Void/None.**

As an optional task, the project could also explore adding support for composite types such as list, dictionary, set, and tuples to further enhance the language's expressiveness.

### Current State

- IRx currently supports a limited set of data types (int32) for translating ASTx objects to LLVM-IR. Enhancements are needed to support a broader range of data types to increase language expressiveness and improve interoperability with various system-level operations.

### Tasks

- [ ] Implement support for floating-point types: float16, float32, and float128.
- [ ] Add support for the boolean type.
- [ ] Extend integer support to include int8, int16, and int64.
- [ ] Integrate support for the string type.
- [ ] *(Optional)* Add support for composite types: list, dictionary, set, and tuples.

### Expected Outcomes

- Enhanced IRx with the ability to translate ASTx objects containing the new data types to LLVM-IR.
- Generation of correct LLVM-IR code that accurately represents operations and data handling for the new types.
- Blog posts for technical reports for the new implementations.

### Details

- **Prerequisites:**
  - Familiarity with LLVM-IR and the llvmlite library.
  - Proficiency in Python.
  - A solid understanding of compiler design, particularly AST manipulation.
  - Basic knowledge of data type representations and operations in programming languages.
- **Duration:** 350 hours
- **Complexity:** Medium
- **Potential Mentor(s):** Ivan Ogasawara, Ana Krelling, Devansh Parmar

### References

- [IRx Documentation](https://irx.arxlang.org)
- [ASTx Repository](https://github.com/arxlang/astx)
- [llvmlite Documentation](https://llvmlite.readthedocs.io)
- [LLVM-IR Reference](https://llvm.org/docs/LangRef.html)
