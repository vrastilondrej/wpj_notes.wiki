### Agree tlačítko jen pro konkrétní jazykovou mutaci
```python
 agree = fields.BooleanField(label=_('Agree to terms'), required=settings.LANGUAGE_CODE == 'CZ')
```
___