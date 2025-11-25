<div align="center">

# Epstein Estate Documents: Investigation Tools

**A curated registry of open source tools for analyzing public records released by the U.S. House Oversight Committee**

[Active Projects](https://github.com/EF20K/Projects) • [Dataset](https://huggingface.co/datasets/tensonaut/EPSTEIN_FILES_20K) • [Report Misuse](https://github.com/EF20K/Safety/issues/)

</div>

---

## About This Project

On November 12, 2025, the U.S. House Oversight Committee released over 20,000 pages of documents from the Epstein estate. This repository catalogs community-developed tools designed to support transparent, responsible analysis of these public records, specifically using the [tensonaut/EPSTEIN_FILES_20K](https://huggingface.co/datasets/tensonaut/EPSTEIN_FILES_20K) dataset hosted on Hugging Face.

> **These documents involve real crimes and real victims.**  
> All work must respect victim privacy and dignity. This is not a typical data science project—approach with appropriate gravity.

---

## Intended Use

These tools are designed to support:

- Professional journalists conducting investigations
- Legal researchers analyzing evidence
- Academic researchers operating under institutional oversight
- Transparency and public accountability efforts

---

## Verification Requirements

> ⚠️ **Mandatory for all users**

AI-powered tools can hallucinate facts, omit critical context, or misinterpret documents. Before treating any finding as fact:

1. **Verify** against original source documents
2. **Cross-check** using multiple analysis methods
3. **Corroborate** through independent sources
4. **Report errors** immediately via the [Safety Repository](https://github.com/EF20K/Safety/issues/)

---

## Getting Started

New to the dataset? Begin here:

📓 **[Dataset_Introduction.ipynb](Dataset_Introduction.ipynb)**

---

## Active Projects Directory

### Document Search & Analysis

| Tool | Description |
|------|-------------|
| [Document Explorer](https://github.com/maxandrews/Epstein-doc-explorer) | AI extracted relationship network visualized as interactive graph. Displays connections between people, organizations, and events with timeline and content filtering. |
| [Natural Language Query Interface](https://agents.vectorize.io/agents/7d84aa5d-84ab-4991-b268-0b379983f57a/chat) | Conversational query system for document search. Responses require verification against source materials. |
| [Document Ranking System](https://github.com/latent-variable/epstein-ranker) | AI-scored prioritization system for investigative leads (0-100 scale). Identifies high priority documents for review. |
| [Ranked Document Viewer](https://epsteingate.org/) | Complete corpus with AI generated importance scores. Filterable by lead type, individuals mentioned, agencies, and full text search. |

### Data Visualization

| Tool | Description |
|------|-------------|
| [Visual Analysis Tools](https://svetimfm.github.io/epstein-files-visualizations/) | See connections between people, organizations, and locations as interactive charts. Helps spot patterns across documents. |

### Derived Datasets

| Dataset | Description |
|---------|-------------|
| [Epstein Email Threads](https://github.com/notesbymuneeb/epstein-emails) | Organized email conversations (5,082 threads, 16,447 messages) with searchable sender/recipient data and timestamps. Makes it easier to track who contacted whom and when. [View on Hugging Face](https://huggingface.co/datasets/notesbymuneeb/epstein-emails) |

---

## Contributing

### Submit a Project

1. **Fork** this repository
2. **Add your project** with:
   - Name and description
   - How it supports open investigation
   - Link to public repository
   - Clear disclosure of AI limitations and verification requirements
3. **Submit a pull request** including a brief statement confirming you will:
   - Respect all redactions
   - Adhere to journalistic ethics standards
   - Report findings responsibly

### Report an Issue

| Type | Action |
|------|--------|
| **Misuse** | Report immediately → [Safety Repository](https://github.com/EF20K/Safety/issues/) |
| **Errors** | Document discrepancies with source materials |
| **Concerns** | Flag problematic usage patterns |

---

## Resources

- [Official Government Release](https://oversight.house.gov/release/oversight-committee-releases-additional-epstein-estate-documents/)
- [Dataset on Hugging Face](https://huggingface.co/datasets/tensonaut/EPSTEIN_FILES_20K)
- [Dataset Documentation](https://github.com/EF20K/Datasets)
- [Safety & Ethics Reporting](https://github.com/EF20K/Safety)
- [Hugging Face Ethics Guidelines](https://huggingface.co/ethics)

---

<div align="center">

**This project involves real crimes with real victims. Conduct all work with appropriate seriousness and care.**

Community-maintained • Supporting accountability through transparency

</div>
