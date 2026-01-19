# IRx

* **Documentation**: https://irx.arxlang.org/
* **License**: BSD 3-Clause: [Link to License](https://opensource.org/licenses/BSD-3-Clause)
* **Code of Conduct**: [Code of Conduct](https://irx.arxlang.org/code_of_conduct)

## Project Idea 1: Integrate IRx with Apache Arrow (C Data Interface)

### Abstract

This project aims to integrate IRx with Apache Arrow by lowering ASTx values into Arrow-compatible memory layouts using the Arrow C Data Interface. The goal is to enable zero-copy, columnar data interoperability between IRx-generated LLVM code and external data-processing systems without linking against Arrow C++ libraries. This integration will position IRx as a columnar-aware intermediate representation suitable for analytics, data pipelines, and cross-language execution.

### Motivation

IRx currently lowers ASTx programs into scalar LLVM-IR values, which limits interoperability with modern data systems. Apache Arrow has become the de facto standard for in-memory columnar data representation across languages and runtimes.

By integrating Arrow at the IR level:

- IRx can interoperate with Python (PyArrow), Rust, C/C++, and JVM ecosystems.
- Data can be shared zero-copy across components.
- IRx becomes suitable for analytics, vectorized execution.

This project focuses on ABI-level integration via the Arrow C Data Interface, avoiding any dependency on Arrow C++ libraries.

### Current State

- IRx lowers ASTx literals and expressions to LLVM-native scalar types (e.g., i32, float)
- No columnar or structured memory model exists
- No standardized data interchange format is supported

### Tasks

- [ ] Introduce an Arrow-aware IR lowering path in IRx
- [ ] Lower ASTx values into Arrow C Data Interface–compatible structures.
- [ ] Enable zero-copy interoperability with external Arrow consumers.
- [ ] Preserve IRx’s existing LLVM backend (no breaking changes).

### Expected Outcomes

- New Arrow-based LLVM backend for IRx.
- Ability to emit Arrow-compatible memory from ASTx programs
- Zero-copy interoperability with Arrow-based systems.
- Clear separation between scalar and columnar IR lowering.
- Documentation and blog posts describing design decisions.

### Details

- **Prerequisites:**
  - Familiarity with LLVM-IR and the llvmlite library.
  - Proficiency in Python.
  - Familiarity with Apache Arrow fundamentals.
  - Memory layout and ABI concepts.
- **Duration:** 350 hours
- **Complexity:** Medium
- **Potential Mentor(s):** Ivan Ogasawara, Yuvi Mittal

### References

- [IRx Documentation](https://irx.arxlang.org)
- [ASTx Repository](https://github.com/arxlang/astx)
- [llvmlite Documentation](https://llvmlite.readthedocs.io)
- [LLVM-IR Reference](https://llvm.org/docs/LangRef.html)
