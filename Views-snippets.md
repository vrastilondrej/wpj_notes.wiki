Generic view
```python
class GenericCategoryView(GenericListView):
    urls = None

    def get_queryset(self):
        return super(GenericCategoryView, self).get_queryset().filter(category_id=self.kwargs['pk'])
```