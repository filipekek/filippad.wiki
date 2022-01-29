
# Contents

* Create a datecode from a year and a quarter: `from_year_quarter`

* Create a string from a datecode: `to_string`

* Get the year and the quarter from a datecode: `to_year_quarter`

* Get the year and the quarter from a string: `get_year_quarter_from_string`

* Create a datecode from a string: `from_string`


# Interface

```python
def from_year_quarter(year: int, quarter: int) -> int:
    """
    Documentation
    """

def to_string(datecode: int) -> str:

def to_year_quarter(datecode: int) -> int, int:

def get_year_quarter_from_string(full_date: str) -> int, int:

def from_string(full_date: str) -> int:
```

