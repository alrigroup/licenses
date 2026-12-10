# ARGL — License Documentation

Operational guide for the ALRI GROUP license suite. The canonical legal texts live in this
repository; the table below explains which text applies to which kind of project.

## Repository layout

| File | License | Intended use |
| :--- | :--- | :--- |
| `LICENSE-ARGNL` | ALRI Group No License | Fully open code: use, modify, distribute and monetize without restriction. |
| `LICENSE-ARGLP` | ALRI Group License Permissive | Open-source and collaborative projects that must stay open and carry attribution. |
| `LICENSE-ARGLFU` | ALRI Group Free Use | Public utilities and standalone tools distributed unmodified. |
| `LICENSE-ARGLR` | ALRI Group License Reserved | Premium, internal or contracted software with warranty and access control. |

`README.md` is the human-facing overview. Each `LICENSE-*` file is the binding text for that
license and must be shipped with the project it governs.

## Choosing a license

| Requirement | ARGNL | ARGLP | ARGLFU | ARGLR |
| :--- | :---: | :---: | :---: | :---: |
| Commercial use | Yes | Yes | Yes | Authorized users only |
| Modification | Yes | Yes, with attribution and share-alike | No | No |
| Redistribution | Yes | Yes | Original only | No |
| Warranty | No | No | No | Yes, while unmodified |
| Source availability | Yes | Yes | Published as-is | Restricted |

Rules of thumb:

- Use **ARGNL** when the goal is maximal reuse, including forks that do not contribute back.
- Use **ARGLP** for shared engineering projects where improvements must remain available to the
  group and the community.
- Use **ARGLFU** for end-user tools that must stay byte-identical to the official release.
- Use **ARGLR** for client work, internal systems and anything that requires support commitments.

## Referencing a license

Projects should link to the raw license text so the reference always resolves to the current
version:

```text
https://raw.githubusercontent.com/alrigroup/licenses/main/LICENSE-ARGLP
```

The repository `LICENSE` file must contain the full text, and `README.md` must name the license and
link to it. A project that changes license must update both in the same commit.

## Governance

- License texts are versioned here; do not fork or reword them inside product repositories.
- A new license requires a reviewed pull request that adds the `LICENSE-*` file, updates the
  overview table and documents the migration path.
- Existing projects keep the license they shipped with until an explicit migration is approved.

## Contact

- Website: https://alrigroup.com
- Organization: https://github.com/alrigroup
- Security and licensing requests: security@alrigroup.com
