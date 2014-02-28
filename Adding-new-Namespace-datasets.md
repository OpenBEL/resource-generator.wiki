A 'standard' format is available to use for adding new namespaces to the resource-generation pipeline. This format uses the following columns:
 1. **ID** - _a unique identifier for the namespace value **required**
 2. **ALTIDS** - any alternative ids
 3. **LABEL** - the preferred label for the namespace value **required** 
 4. **SYNONYM** - alternative labels, pipe-delimited
 5. **DESCRIPTION** - documentation text
 6. **TYPE** - the encoding for the namespace value (e.g., 'O' for pathology, 'C' for complex) **required**
 7. **SPECIES** - the species associated with the namespace value, if any
 8. **XREF** - equivalent values from other BEL namespaces, pipe-delimited. Must include a recognized prefix to be used for generating equivalences
 9. **OBSOLETE** - flag obsolete values with '1'
 10. **PARENTS** - any parent terms, valid for _ID isA PARENT_
 11. **CHILDREN** - any child terms, valid for _CHILD isA ID_


Examples of namespace data in this format can be found for the following namespaces:
 1. [SFAM](https://github.com/OpenBEL/resource-generator/blob/master/datasets/selventa-protein-families.txt) - Selventa protein families 
 2. [SCHEM](https://github.com/OpenBEL/resource-generator/blob/master/datasets/selventa-legacy-chemical-names.txt) - Selventa legacy chemical names
 3. [SCOMP](https://github.com/OpenBEL/resource-generator/blob/master/datasets/selventa-named-complexes.txt) - Selventa named complexes
 4. [SDIS](https://github.com/OpenBEL/resource-generator/blob/master/datasets/selventa-legacy-diseases.txt) - Selventa legacy diseases




