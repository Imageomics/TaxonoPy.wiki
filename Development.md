### Setup

Clone the repository and install the package in development mode with an activated virtual environment:

```console
git clone git@github.com:Imageomics/TaxonoPy.git
cd TaxonoPy
```

Set up and activate a virtual environment.

Install the package in development mode:

```console
pip install -e ".[dev]"
```

### OpenAPI Specification Managment and Type Generation

`TaxonoPy` uses GNVerifier to generate and integrates with its API from its OpenAPI specification.

The script that handles this is `scripts/generate_gnverifier_types.py`, which saves `api_specs/gnverifier_openapi.json` and from this produces `src/taxonopy/types/gnverifier.py`.

To check for changes in the OpenAPI specification, run:
```console
python scripts/generate_gnverifier_types.py
```
