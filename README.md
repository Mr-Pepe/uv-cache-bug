1. Clone this repo
2. `uv run main.py` -> Works
3. `cp packages/package_a/src/package_a/schemas/schema_a.py packages/package_a/src/package_a/schemas/schema_b.py`
4. In `main.py`, change `from package_a_schemas.schema_a import Schema` to `from package_a_schemas.schema_b import Schema`
5. `uv run main.py` -> Crashes
6. `rm -rf .venv && uv run main.py` -> Crashes
7. `uv cache clean package_a_schemas` -> No cache entries found
8. `uv cache clean && rm -rf .venv && uv run main.py` -> Works
