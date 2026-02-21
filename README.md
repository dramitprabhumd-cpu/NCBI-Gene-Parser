# Entrez-Gene-Parser 🧬

A Python-based bioinformatics tool to search, fetch, and analyze genetic sequences directly from the NCBI Entrez databases.

## 🚀 Features
- **Keyword Search:** Search for sequences using organism names and disease conditions.
- **Advanced Filtering:** Filters results by sequence length (`[SLEN]`) and molecule type (`[PROP]`).
- **Feature Extraction:** Programmatically dissects transcripts into:
  - 5' Untranslated Region (5' UTR)
  - Coding Sequence (CDS)
  - 3' Untranslated Region (3' UTR)
- **Metadata Analysis:** Extracts species taxonomy, publications, and sequence versions.

## 📦 Requirements
- Python 3.x
- [Biopython](https://biopython.org/) (`pip install biopython`)

## 🛠️ How It Works
The script uses the `Entrez` module to perform a two-step "Search-then-Fetch" operation:
1. **ESearch:** Finds the unique Accession IDs matching the query.
2. **EFetch:** Retrieves the full GenBank record.
3. **SeqIO:** Parses the record to identify biological features.

## 📊 Example Output
For the query `HBB[GENE] AND Homo sapiens[ORGN]`:
- **mRNA Length:** 628 bp
- **5' UTR:** 365 bp
- **CDS:** 263 bp
- **3' UTR:** 0 bp (Note: Varies by transcript isoform)

```python
Entrez.email = "dramitprabhu.md@gmail.com"
