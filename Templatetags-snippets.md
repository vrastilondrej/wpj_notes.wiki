
***


* Vloží 3 generické objekty ze seznamu products_list 
```python
@register.inclusion_tag('generic/product_box.html')
def insert_productbox():
   
    # Returns 3 products
    
    return {
        'products_list': Generic.objects.all()[0:3],
    }

```
***
* Vloží 5 produktů s možností seřazení 
```python
def insert_genericbox(count=5, order=None):
    
   # Inserts box for Generic model

   # Parameters:

   # :param count: number of objects to return
   # :param order: ordering of objects. For example '-date' sorts by date, latest first.
   
    objects = Generic.objects.order_by('position')
    if order:
         objects = objects.order_by(order)
    return Context({'object_list': objects[0:count]})

```
***
* Zobrazí 5 produktů (možno vzít jen z určité kategorie)
```python
@register.inclusion_tag('generic/generic_box.html', takes_context=True)
def insert_productsbox(context, count=5, order='-id', category=None, type='product'):
    if category:
        qs = Generic.objects.get(url=category).get_descendants()
    else:
        qs = Generic.objects
    return {
        'request': context['request'],
        'object_list': qs.filter(type=type, visible=True).order_by(order).prefetch_related('images')[0:count]
    }

```

