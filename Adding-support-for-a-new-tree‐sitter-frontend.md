## Building the language
**Requirements**:
* Git clone URL of the tree-sitter parser

**Steps**:
1. Add new entry to skema/program_analysis/CAST/tree_sitter_parsers/languages.yml. 
```yaml
matlab:
  tree_sitter_name: tree-sitter-matlab
  clone_url: https://github.com/acristoffers/tree-sitter-matlab.git
  supports_comment_extraction: True
  supports_fn_extraction: True
```
2. Run build_parsers.py. Adding an entry to languages.yml will automatically create a new command line argument for build_parsers.py.
```bash
python  build_languages.py --matlab
```

## Using the tree-sitter parser
**Requirements:**
* tree-sitter parser built using above steps

**Steps:**
1. Import the path to the tree-sitter library. 
```python
from skema.program_analysis.CAST.tree_sitter_parsers.build_parsers import INSTALLED_LANGUAGES_FILEPATH
```
2. Create the Language object. This is used for parsing or running queries.
```python
language_object = Language(INSTALLED_LANGUAGES_FILEPATH, "matlab")
```
3. Parse the source code using the language object created above. Note that the source code needs to be a bytes object rather than a string.
```python
parser = Parser()
parser.set_language(language_object)
tree = parser.parse(bytes(self.source, "utf8"))
```