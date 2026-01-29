# Test Suite for Stock Price Prediction Project

This folder is intended for unit and integration tests to ensure code quality and correctness.

## Suggested Structure
- **test_data_loader.py**: Test data loading, file reading, and preprocessing functions
- **test_feature_engineer.py**: Test feature engineering and indicator calculations
- **test_models.py**: Test model training, saving, loading, and prediction
- **test_trainer.py**: Test the end-to-end training pipeline
- **test_utils.py**: Test utility/helper functions

## Example Test (test_utils.py)
```python
import pytest
from src.utils import some_helper_function

def test_some_helper_function():
	assert some_helper_function(2, 3) == 5
```

## How to Run Tests

```bash
pytest tests/
```

## Notes
- Add test files as needed for new modules or features.
- Use mock data or fixtures for testing data-dependent code.
- Ensure all tests pass before submitting code changes.
