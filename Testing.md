## Tests

The full suite pins every formula to a real value — from day length to the
precession checksum — so a regression can't hide.

```bash
pip install -r requirements.txt
python -m pytest tests
```
