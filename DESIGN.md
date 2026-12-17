# luril-cdata-map design notes

These design notes explain why luril-cdata-map keeps its cdata map report sorted, small and free of runtime dependencies.

Goal: cdata map for XML documents. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Attribute order is not significant, so canonical form needs sorting, so this case is handled explicitly.
