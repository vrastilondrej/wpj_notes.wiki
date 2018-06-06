
|     popis    | tag                 |
|------------|---------------------|
| textové pole | models.CharField    |
| HTML pole    | HTMLField           |
| boolean      | models.BooleanField |
| float        | models.FloatField   |
| integer      | models.IntegerField |

_Příklad použití:_
```python
    description = HTMLField(_('Product/Category Description'), null=True, blank=True)
```

**Choices:**
```python
PRODUCT_TYPES = (
        ('product', _('Product')),
        ('category', _('Category')),
    )
    type = models.CharField(_('This item is'), choices=PRODUCT_TYPES, max_length=10, default='product')
```
