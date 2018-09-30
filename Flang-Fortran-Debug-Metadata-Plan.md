# Flang Fortran Debug Metadata Plan

The table below summarizes the status of Fortran debug metadata support in Flang and the Flang-specific version of LLVM.

| *Area* | *Feature* | *Status* | *LLVM IR Metadata* | *DWARF Information* |
| :--------| :-----------| :---------| :-----------| :-----------|
CHARACTER type | CHARACTER type with deferred length | Not Complete | Need to emit !DIStringType(..., stringLength:, stringLengthExpression:) | Need to emit DW_TAG_variable, DW_TAG_string_type, DW_AT_string_length
Arrays | Explicit array dimensions | Completed | Emit !DIFortranArrayType, !DIFortranSubrange | Emit DW_TAG_variable, DW_TAG_array_type, DW_TAG_subrange_type
Arrays | Adjustable arrays | Completed | Emit !DIFortranArrayType, !DIFortranSubrange | Emit DW_TAG_variable, DW_TAG_array_type, DW_TAG_subrange_type
Arrays | Assumed size arrays | Completed | Emit !DIFortranArrayType, !DIFortranSubrange | Emit DW_TAG_variable, DW_TAG_array_type, DW_TAG_subrange_type
Arrays | Assumed shape arrays | Completed | Emit !DIFortranArrayType, !DIFortranSubrange | Emit DW_TAG_variable, DW_TAG_array_type, DW_TAG_subrange_type
Modules | Module variables | Completed | Emit !DIModule, !DIGlobalVariable | Emit DW_TAG_module, DW_TAG_variable
Modules | Module imports | Completed | Emit !DIModule, !DIImportedEntity, !DIGlobalVariable | Emit DW_TAG_module, DW_TAG_imported_module, DW_TAG_variable
COMMON Blocks | Named common variables | Actively working on | Will emit !DICommonBlock, !DIGlobalVariable | Will emit DW_TAG_common_block, DW_TAG_variable
COMMON Blocks | Unnamed common variables | Actively working on | Will emit !DICommonBlock, !DIGlobalVariable | Will emit DW_TAG_common_block, DW_TAG_variable
Procedures | Pure procedures | To Do | Need to emit !DISubprogram(…, flags: DIFlagPure) | Need to emit DW_AT_pure
Procedures | Elemental procedures | To Do | Need to emit !DISubprogram(…, flags: DIFlagElemental) | Need to emit DW_AT_elemental
Procedures | Recursive procedures | To Do | Need to emit !DISubprogram(…, flags: DIFlagRecursive | Need to emit DW_AT_recursive
Procedures | Alternate entries | To Do | Need to emit !DIEntryPoint | Need to emit DW_AT_entry_point
Allocatables, Pointers | Variable metadata | To Do |
C Interop |  | To Do |
Finalization |  | To Do |
Associate | Associate names | To Do |