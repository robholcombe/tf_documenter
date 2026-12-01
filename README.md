# TF Documenter


![Status: Unsupported](https://img.shields.io/badge/Status-Unsupported-lightgrey?labelColor=grey&style=flat)



The project is a small, single-purpose Python application organized into five main modules:

| Module | Responsibility |
|---|---|
| `main.py` | Command-line entry point and processing workflow |
| `terraform_parser.py` | Provider detection and HCL parsing |
| `utils.py` | Provider mappings and Terraform resource classification |
| `docx_generator.py` | DOCX document construction |
| `diagram_generator.py` | Architecture and networking PNG generation |

### Processing workflow

```text
Terraform directory
        │
        ▼
Detect provider
AWS / Azure / Google Cloud
        │
        ▼
Parse .tf files with python-hcl2
        │
        ▼
Categorize resources
        │
        ├──► Generate conceptual diagram
        ├──► Generate networking diagram
        └──► Generate DOCX document
                 │
                 ▼
         Clean temporary PNG files
```

### Supported providers

- **AWS**
- **Azure Resource Manager**
- **Google Cloud Platform**

Provider detection searches recursively for `.tf` files containing a matching `provider "<name>"` block.

## Installation

Python 3.9 or newer is recommended.

```bash
git clone https://github.com/robholcombe/tf_documenter.git
cd tf_documenter
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

The Graphviz executable is also required for diagram generation:

```bash
# Ubuntu/Debian
sudo apt-get install graphviz

# macOS
brew install graphviz
```

## Usage

Package-style execution:

```bash
python -m terraform_documenter.main \
  --directory /path/to/terraform
```

Direct execution:

```bash
python main.py \
  --directory /path/to/terraform
```

The `--directory` or `-d` option is required.

Example output:

```text
Step 1: Detecting cloud provider...
Provider detected: AWS
Step 2: Parsing Terraform files...
Found 12 variables and resources across multiple categories.
Step 3: Generating diagrams...
Diagrams saved to conceptual_diagram.png and networking_diagram.png
Step 4: Generating Solution Design Document...
Successfully generated SDD: Solution_Design_Document_AWS.docx
Step 5: Cleaning up temporary diagram files...
Cleanup successful.
``>

## Generated files

For AWS input, the tool generates:

```text
Solution_Design_Document_AWS.docx
```

The tool creates temporary PNG files named:

```text
conceptual_diagram.png
networking_diagram.png
```

They are removed after the DOCX has been written.

## DOCX structure

The generated document includes:

1. Introduction and detected provider
2. Executive summary
3. Conceptual architecture and diagram
4. Networking design and diagram
5. Compute and storage
6. Security and identity
7. Terraform variables
8. Appendix containing a raw resource inventory

## Architecture details

### Parsing

`terraform_parser.py` uses `python-hcl2` to load Terraform HCL files recursively.

It extracts:

- `resource` blocks
- `variable` blocks
- `module` blocks

Resources are mapped to broad internal categories such as:

- Networks and subnets
- Compute instances
- Databases
- Storage
- Containers
- Serverless services
- Security and identity
- Load balancing
- Monitoring

The mappings are defined in `RESOURCE_MAP` in `utils.py`.

### Diagram generation

`diagram_generator.py` uses the `diagrams` package, which in turn relies on Graphviz.

It has two output modes:

- **Conceptual architecture:** provider resources grouped into networking, compute, database, storage, and security clusters.
- **Networking and security:** VPC/VNet-style boundaries, subnets, gateways, route tables, and compute placement.

AWS and GCP receive provider-specific nodes and relationships. Azure diagram support is currently limited: provider detection succeeds, but diagram creation falls back to an unsupported-provider placeholder.

### DOCX generation

`docx_generator.py` uses `python-docx` to generate the document.

It dynamically:

- Counts major architectural components.
- Builds an executive summary.
- Inserts and scales generated diagrams.
- Creates tables for compute, storage, firewall, identity, and variable data.
- Produces a resource list organized by category.

## Dependencies

`requirements.txt`:

```text
python-docx
python-hcl2
diagrams
Pillow
```

Notable dependency usage:

- `python-hcl2` — Terraform/HCL parsing
- `python-docx` — DOCX document generation
- `diagrams` — architecture diagram generation
- `Pillow` — image dimension inspection

## Known limitations

- Provider detection relies on literal `provider "<name>"` text.
- Mixed-provider configurations select the first provider found.
- Azure resource parsing is supported, but Azure diagrams are not implemented.
- The parser assumes `hcl2.load()` exposes some values as lists.
- Resource relationships are mostly logical or name-based rather than derived from Terraform references.
- Output files are written to the current working directory.
- No tests, lint configuration, or CI workflow are currently included.
- Terraform modules are detected, but their source contents are not recursively parsed.
- Diagram and DOCX cleanup occurs only after successful generation.


## License
[MIT](https://choosealicense.com/licenses/mit/)
