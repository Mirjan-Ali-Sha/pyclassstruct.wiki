# PyClassStruct

A powerful CLI tool that converts simple Python scripts to well-organized class-based structures.

## Installation

```bash
pip install pyclassstruct
```
OR From Source Code


```bash
git clone https://github.com/Mirjan-Ali-Sha/pyclassstruct.git
```

```bash
cd pyclassstruct
```

```bash
pip install -e .
```

## Usage

### Analyze Python Files

Analyze files/folders to generate a report and classes.txt:

```bash
# Analyze a folder
pyclassstruct analyze ./tests/sample_scripts
```
OR

```bash
pyclassstruct analyze ./tests/sample_scripts --force
```

#### Analyze a single file
```bash
pyclassstruct analyze ./my_script.py
```

This generates:
- `report.txt` - Statistics and structure visualization
- `classes.txt` - Proposed class structure (edit this to customize)

#### classes.txt Format

```txt
# PyClassStruct Class Definitions
# Format: ClassName: function1, function2, function3
# Edit this file to customize the class structure
# Then run: pyclassstruct convert <path>

FileHandler: read_file, write_file, append_file, delete_file, read_json, write_json, parse_json, format_json, validate_path, ensure_directory, list_files
Factory: init_product, create_product, generate_product_id
Manager: get_product, update_product, delete_product, product_to_string, product_to_repr, compare_products, products_equal, product_hash, get_product_item, set_product_item, format_price, product_enter, call_product
DatabaseManager: create_user, delete_user, update_user, get_user, validate_user_data, connect_database, query_database, save_to_database, delete_from_database, update_in_database, hash_password, validate_email
IterProductsHandler: iter_products
CountProductsHandler: count_products
ContainsProductHandler: contains_product
ValidateProductDataHandler: validate_product_data
ProductExitHandler: product_exit
FormatDateHandler: format_date
GenerateIdHandler: generate_id
```
#### report.txt Format
```txt
============================================================
PYSTRUCT ANALYSIS REPORT
============================================================
Generated: 2025-12-15 00:11:26

Source: C:\Users\acer\Downloads\Documents\to_class\pyclassstruct\tests\sample_scripts
Type: Folder analysis
Files analyzed: 3

------------------------------------------------------------

STATISTICS
------------------------------
Total functions found:     46
Total global variables:    7
Proposed classes:          11
Methods (in classes):      46
Properties (from globals): 0

------------------------------------------------------------

FUNCTIONS DETECTED
------------------------------
  • read_file(filepath) -> calls: open, read, validate_path
  • write_file(filepath, content) -> calls: validate_path, dirname, open
  • append_file(filepath, content) -> calls: open, write, validate_path
  • delete_file(filepath) -> calls: remove, validate_path, exists
  • read_json(filepath) -> calls: parse_json, read_file
  • write_json(filepath, data) -> calls: format_json, write_file
  • parse_json(content) -> calls: loads
  • format_json(data) -> calls: dumps
  • validate_path(filepath) -> calls: ValueError, normpath
  • ensure_directory(dirpath) -> calls: makedirs, exists
  • list_files(directory, extension) -> calls: listdir, validate_path, endswith
  • init_product(product_id, name, price)
  • create_product(name, price, category) -> calls: generate_product_id, init_product
  • get_product(product_id) -> calls: get
  • update_product(product_id) -> calls: update, get_product
  • delete_product(product_id)
  • product_to_string(product_id) -> calls: get_product
  • product_to_repr(product_id) -> calls: get_product
  • compare_products(product_id1, product_id2) -> calls: get_product
  • products_equal(product_id1, product_id2) -> calls: get_product
  • product_hash(product_id) -> calls: get_product, hash
  • iter_products(()) -> calls: values, iter
  • count_products(()) -> calls: len
  • contains_product(product_id)
  • get_product_item(product_id, key) -> calls: get_product
  • set_product_item(product_id, key, value) -> calls: get_product
  • generate_product_id(()) -> calls: str, uuid4
  • format_price(price, currency)
  • validate_product_data(name, price) -> calls: len, ValueError
  • product_enter(product_id) -> calls: print, get_product
  • product_exit(product_id, exc_type, exc_val, exc_tb) -> calls: print
  • call_product(product_id, action) -> calls: format_price, get_product, delete_product
  • create_user(username, email, password) -> calls: hash_password, save_to_database, validate_user_data
  • delete_user(user_id) -> calls: delete_from_database, get_user
  • update_user(user_id) -> calls: update_in_database, get_user
  • get_user(user_id) -> calls: query_database
  • validate_user_data(username, email) -> calls: len, validate_email, ValueError
  • connect_database(()) -> calls: print
  • query_database(table, filters) -> calls: print, connect_database
  • save_to_database(table, data) -> calls: print, connect_database
  • delete_from_database(table, record_id) -> calls: print, connect_database
  • update_in_database(table, record_id, data) -> calls: print, connect_database
  • hash_password(password) -> calls: sha256, hexdigest, encode
  • validate_email(email) -> calls: bool, match
  • format_date(date_obj) -> calls: strftime
  • generate_id(()) -> calls: str, uuid4

------------------------------------------------------------

GLOBAL VARIABLES DETECTED
------------------------------
  • DEFAULT_ENCODING: str = 'utf-8'
  • BUFFER_SIZE: int = 8192
  • product_cache: dict = {}
  • DEFAULT_CURRENCY: str = 'USD'
  • DATABASE_URL: str = 'postgresql://localhost/mydb'
  • MAX_RETRIES: int = 3
  • TIMEOUT: int = 30

------------------------------------------------------------

PROPOSED CLASS STRUCTURE
------------------------------

  class FileHandler:
    # Auto-detected class grouping 11 related functions
    # Methods:
    #   - read_file()
    #   - write_file()
    #   - append_file()
    #   - delete_file()
    #   - read_json()
    #   - write_json()
    #   - parse_json()
    #   - format_json()
    #   - validate_path()
    #   - ensure_directory()
    #   - list_files()

  class Factory:
    # Auto-detected class grouping 3 related functions
    # Methods:
    #   - init_product()
    #   - create_product()
    #   - generate_product_id()

  class Manager:
    # Auto-detected class grouping 13 related functions
    # Methods:
    #   - get_product()
    #   - update_product()
    #   - delete_product()
    #   - product_to_string()
    #   - product_to_repr()
    #   - compare_products()
    #   - products_equal()
    #   - product_hash()
    #   - get_product_item()
    #   - set_product_item()
    #   - format_price()
    #   - product_enter()
    #   - call_product()

  class DatabaseManager:
    # Auto-detected class grouping 12 related functions
    # Methods:
    #   - create_user()
    #   - delete_user()
    #   - update_user()
    #   - get_user()
    #   - validate_user_data()
    #   - connect_database()
    #   - query_database()
    #   - save_to_database()
    #   - delete_from_database()
    #   - update_in_database()
    #   - hash_password()
    #   - validate_email()

  class IterProductsHandler:
    # Standalone function as class
    # Methods:
    #   - iter_products()

  class CountProductsHandler:
    # Standalone function as class
    # Methods:
    #   - count_products()

  class ContainsProductHandler:
    # Standalone function as class
    # Methods:
    #   - contains_product()

  class ValidateProductDataHandler:
    # Standalone function as class
    # Methods:
    #   - validate_product_data()

  class ProductExitHandler:
    # Standalone function as class
    # Methods:
    #   - product_exit()

  class FormatDateHandler:
    # Standalone function as class
    # Methods:
    #   - format_date()

  class GenerateIdHandler:
    # Standalone function as class
    # Methods:
    #   - generate_id()

============================================================
END OF REPORT
============================================================
```

### Convert to Structured Classes

Convert scripts to a class-based structure:
**[OPTIONAL - Recommended]**: classes.txt (either create this file manually or run `pyclassstruct analyze ./my_scripts` or `pyclassstruct analyze my_scripts.py`)

```bash
# Convert using auto-detection or existing classes.txt
pyclassstruct convert ./tests/sample_scripts

# Convert a single file
pyclassstruct convert ./my_script.py
```

This creates a `structured/` folder with organized class files.

## Features

- 🔍 **Smart Detection**: Automatically groups related functions into classes
- 📊 **Dependency Analysis**: Detects function call relationships
- 🏷️ **Naming Patterns**: Groups functions by common prefixes
- 📁 **Flexible Input**: Works with single files or entire folders
- 📝 **Customizable**: Edit classes.txt to define your own structure

## License

MIT License